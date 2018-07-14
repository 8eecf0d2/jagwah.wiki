The Jagwah Router can be used to perform tasks when the URL (history api) changes.

## Usage

You can add Routes to Jagwah with the `Route()` method.

```ts
jagwah.Route(Route)
```

## Path
All Routes require a static `$route` property to be set which should be a relative URL.

```ts
import { Jagwah } from 'jagwah';
​
const jagwah = new Jagwah();

export class AccountRoute {
  static $route = '/account';
  constructor() {}
}

jagwah.Route(AccountRoute);
```

## Before & After

The `before` and `after` methods of a Route should be async methods and will be called _before_ and _after_ a route has been rendered. Once the `before` method has been called an internal `jagwah.update()` will be called which makes it the perfect time to set a different template.

```ts
import { Jagwah } from 'jagwah';
import { AccountTemplate } from '../templates';
​
const jagwah = new Jagwah();

export class AccountRoute {
  static $route = '/account';
  constructor() {}
  public async before() {
    jagwah.template(AccountTemplate);
  }
  public async after() {
    // ...
  }
}
jagwah.Route(AccountRoute);
```