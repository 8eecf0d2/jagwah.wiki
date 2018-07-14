Providers are used to manage state within your Jagwah Application.

Providers are only constructed once and can be injected throughout Jagwah.

## Usage

You can add Providers to Jagwah with the `Provider()` method.

```ts
jagwah.Provider(Provider);
```

## Naming

All Providers must be named for dependency injection and by default the constructor name will be used.
```ts
@Provider('$account')
class AccountProvider {
  constructor() {}
}
​
jagwah.Provider(AccountProvider);
// '$account';
```