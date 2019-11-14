* API namespace constrained to JSON.
* Version namespace for being backward compatible with api-clients if there are changes in the future.
* `recommended_activity` as a single resource, allowing a hypothetical `recommended_activities`.

```
namespace :api, constraints: { format: 'json' } do
  namespace :v1 do
    resources :activities, only: :index
    resource :recommended_activity, only: :show
  end
end
```