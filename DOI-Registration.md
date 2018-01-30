DOI registration via the DataCite API is enqueued automatically on object creation. In order to support this, DataCite API credentials must be in place on the production server.

## Updating DataCite Credentials

DataCite credentials are configured as environment variables via `.env`.

## DOI Error Handling and Job Retries

Errors sometimes happen in DOI registration job processing. In the normal case, our strategy for handling these errors is to allow them to pass through to the job queue backend (`http://mahonia.example.com/sidekiq`), where they can be automatically retried.

SideKiq holds onto failed jobs and retries them with an increasing time delay, about 25 times in 21 days. Jobs can also be retried manually from the SideKiq web UI. If Honeybadger is enabled it will track the errors coming from jobs. These two interfaces make up our strategy for tracking and handling job failures. Some failures may require action to resolve, either through quality control of repository content or deploying bug fixes.

When an error should not be retried, we handle and log them in the application's error log. We currently catch errors caused by attempts to access permanently deleted content (`ActiveJob::DeserializationError` caused by `Ldp::Gone`).