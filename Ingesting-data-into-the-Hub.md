### Ingesting data into the Hub's MongoDB

This assumes that you have followed the instructions in the [README](https://github.com/gdg-x/hub/blob/develop/README.md) and have a local version of the Hub running locally and connecting to a running [MongoDB](https://github.com/gdg-x/hub/wiki/MongoDB-Config) instance.

This also requires the installation of a proper REST client like [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop?utm_source=chrome-ntp-icon) for Chrome.

#### Setup

1. Create a POST request to `http://localhost:9000/api/v1/admin/tasks`
1. Under Authorization select `No Auth`
1. Under Body, select `x-www-form-urlencoded`
1. For Key enter, `task_type`

#### Chapters
- For Value enter, `fetch_chapters`

#### Events
- For Value enter, `fetch_events`

#### GDEs
- For Value enter, `fetch_gdes`

#### Google+ Posts
- For Value enter, `fetch_plus_posts`

#### Daily Metrics
- For Value enter, `daily_metrics`

#### Monthly Metrics
- For Value enter, `monthly_metrics`