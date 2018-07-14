Providers are used to manage state within your Jagwah Application.

Providers are only constructed once and can be injected throughout Jagwah.

## Usage

You can add Providers to Jagwah with the `Provider()` method.

```ts
jagwah.Provider(Provider);
```

## Naming

All Providers must be named for dependency injection, appending a `$` before the name of the provider is a Jagwah convention but not required.
```ts
@Provider('$account')
class AccountProvider {
  constructor() {}
}
​
jagwah.Provider(AccountProvider);
// '$account';
```