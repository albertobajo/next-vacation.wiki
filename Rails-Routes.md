```
namespace :api, constraints: { format: 'json' } do
  namespace :v1 do
    resources :activities, only: :index
    resource :recommended_activity, only: :show
  end
end
```

* API namespace constrained to JSON.
* Versioning namespace for being backward compatible with api-clients in the future.