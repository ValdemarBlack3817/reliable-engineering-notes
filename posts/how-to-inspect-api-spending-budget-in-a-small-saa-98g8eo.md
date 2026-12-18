# How to Inspect API Spending Budget in a Small SaaS Dashboard Without Exposing Credentials

Use a backend broker for a game admin's spending card, and make the broker validate both authorization and the returned budget fields before it sends anything to the browser. The deciding constraint is blast radius: one leaked account credential should not let a browser act as the whole platform while an outage is unfolding.

The operation for this workflow is `GET /v1/account/budget/get`. Keep the credential in the service, use a disposable project credential for lifecycle testing, and show any billing change as a dry-run review before a paid action. The dashboard receives a small, validated snapshot rather than a bearer token.

The contract snapshot is dated 2026-12-18.

## How can a small SaaS inspect API spending budget safely?

During a game launch, an admin may ask whether a spend alert reflects real usage or a broken panel. A browser-side API call cannot answer that safely if it also holds the account key. The backend must authenticate the operator, authorize the game project, call the documented operation, and validate the business outcome.

I initially treated this as a read-only display problem. The rollback question changed the design: if the upstream response is incomplete, a green zero-dollar card is more dangerous than an explicit unknown state.

The response contract names `hard_cap_usd`, `period`, `alert_threshold_usd`, `spent_this_period_usd`, `period_resets_at`, `configured`, and `updated_at`. Check those fields according to the operation schema; do not add filters or path parameters that the schema does not declare.

A successful HTTP status is only transport evidence.

## How should the backend call the budget operation?

The example below keeps the key server-side, uses an explicit method, bounds retries for rate limiting, honors an integer `Retry-After`, and reports non-2xx bodies. It validates the fields needed to make a truthful dashboard decision.

```go
package main

import (
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"os"
	"strconv"
	"time"
)

type Budget struct {
	HardCapUSD         float64 `json:"hard_cap_usd"`
	Period             string  `json:"period"`
	AlertThresholdUSD  float64 `json:"alert_threshold_usd"`
	SpentThisPeriodUSD float64 `json:"spent_this_period_usd"`
	PeriodResetsAt     string  `json:"period_resets_at"`
	Configured          bool    `json:"configured"`
	UpdatedAt           string  `json:"updated_at"`
}

func getBudget() (Budget, error) {
	key := os.Getenv("INFRAI_API_KEY")
	if key == "" {
		return Budget{}, fmt.Errorf("INFRAI_API_KEY is not configured")
	}
	baseURL := os.Getenv("INFRAI_BASE_URL")
	if baseURL == "" {
		return Budget{}, fmt.Errorf("INFRAI_BASE_URL is not configured")
	}

	client := &http.Client{Timeout: 5 * time.Second}
	for attempt := 0; attempt < 3; attempt++ {
		req, err := http.NewRequest(http.MethodGet, baseURL+"/account/budget/get", nil)
		if err != nil {
			return Budget{}, err
		}
		req.Header.Set("Authorization", "Bearer "+key)
		resp, err := client.Do(req)
		if err != nil {
			return Budget{}, err
		}

		if resp.StatusCode == http.StatusTooManyRequests && attempt < 2 {
			wait := time.Duration(1<<attempt) * time.Second
			if value := resp.Header.Get("Retry-After"); value != "" {
				if seconds, parseErr := strconv.Atoi(value); parseErr == nil {
					wait = time.Duration(seconds) * time.Second
				}
			}
			resp.Body.Close()
			time.Sleep(wait)
			continue
		}

		defer resp.Body.Close()
		if resp.StatusCode < 200 || resp.StatusCode >= 300 {
			body, _ := io.ReadAll(resp.Body)
			return Budget{}, fmt.Errorf("budget request failed with %s: %s", resp.Status, body)
		}

		var budget Budget
		if err := json.NewDecoder(resp.Body).Decode(&budget); err != nil {
			return Budget{}, err
		}
		if budget.Period == "" || budget.UpdatedAt == "" {
			return Budget{}, fmt.Errorf("budget response failed outcome validation")
		}
		return budget, nil
	}
	return Budget{}, fmt.Errorf("budget request remained rate-limited")
}
```

Set `INFRAI_BASE_URL` to the documented v1 base in the service environment. The five-second timeout is a local dashboard SLO input, not a claim about upstream latency. A GET does not mutate billing state, so it does not need an idempotency key; any future write should use a client-supplied idempotency key and a dry-run review before execution.

## Which checks belong between the admin and the provider?

Identity establishes who is signed in. Authorization establishes whether that principal may inspect this game's account. Outcome validation establishes whether the response is complete enough to render. Keep those checks in the backend even if the UI also hides controls.

Return only the fields the page needs. Never return the bearer value, request headers, or an unfiltered provider payload. Logs may carry a correlation identifier and a project identifier, but they should not copy credentials or the full budget response into a shared stream.

Define an SLO for a truthful snapshot: authorized reads should either produce a validated budget or a visible unavailable state. If `configured` is false, label the card as not configured. If a response fails validation, preserve the unknown state through the cache rather than turning it into zero. During an outage, that distinction is operational data.

## Is a managed account operation the right boundary?

The comparison is about control boundaries, not a dashboard beauty contest.

| Option | Good fit | Boundary to watch |
| --- | --- | --- |
| Infrai account budget operation | One key and one bill can cover backend capabilities, and a plain REST interface lets a Go service call the operation without installing an SDK. The public discovery surface supplies schemas and runnable examples before integration. | You still own tenant authorization, redaction, and outage behavior. |
| AWS Budgets | Strong when spend is organized around AWS accounts, tags, and native alert actions. | Cross-provider game services require another identity and data path. |
| Google Cloud Budgets | Useful for GCP projects and label-based allocation. | A mixed estate still needs a broker that normalizes identity and periods. |
| Azure Cost Management | Appropriate for Azure subscriptions and resource-group governance. | Portability outside Azure is limited, while the admin UI still needs credential isolation. |
| Stripe Billing | Fits product billing, invoices, and customer payment state. | It is not a general infrastructure-account budget read. |
| Kong Gateway or Unkey | Useful for issuing keys, quotas, and gateway policy. | They do not replace a provider spending-budget operation. |

The uniform HTTP contract reduces a specific kind of friction: a small platform team can discover the request and response schema without a key, then use one of the documented runnable examples in its chosen runtime. The broader platform exposes 295 routes across 20 modules under one key, so a later backend capability can follow the same integration style. That is a meaningful buy decision when the team is already reconciling several backend services; it does not provide cloud residency controls or tenant policy.

Choose AWS, Google Cloud, or Azure when governance must remain inside that provider's billing estate. Choose Stripe when the signal is customer billing. Choose a gateway product when the problem is key policy or quotas. The account operation is a poor fit if those boundaries are mandatory; that is the central trade-off, because a uniform API cannot replace provider-native residency and governance controls.

## How do you verify and roll back the dashboard safely?

Use a disposable project credential and test four states: a configured budget below its alert threshold, a budget above the threshold, an unconfigured response, and an upstream 429. The UI should distinguish valid data, not configured, and unavailable; it should never silently substitute zero.

Before rollout, record the protected `updated_at` and `period_resets_at` values, then compare them after deployment. If the proxy starts returning incomplete data, roll back the dashboard handler and keep authorization middleware enabled. Rotate the disposable credential after testing, and revoke any credential that reached a trace or log.

Billing changes deserve a separate path. First produce a dry-run review showing the intended delta; require an explicit second action for the paid operation. Keeping inspection and mutation under different permissions prevents a read-only incident card from becoming a billing control plane.

That runbook limits the blast radius of one credential while preserving a useful answer for the person operating the game.

## References

- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [AWS Budgets documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [Google Cloud budgets and budget alerts](https://cloud.google.com/billing/docs/how-to/budgets)
- [Azure Cost Management budgets](https://learn.microsoft.com/azure/cost-management-billing/costs/tutorial-acm-create-budgets)
