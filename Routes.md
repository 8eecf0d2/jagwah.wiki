The Jagwah Router can be used to perform tasks when the URL (history api) changes.

## Usage

You can add Routes to Jagwah with the `Route()` method.

```ts
jagwah.Route(Route)
```

## Path
All Routes require a static `$route` property to be set which should be a relative URL.

```ts
@Route('/account')
export class AccountRoute {
  constructor() {}
}
```

## Before & After

The `before` and `after` methods of a Route can be async methods and will be called _before_ and _after_ a route has been rendered. Once the `before` method has been called an internal `jagwah.update()` which will update any Templates and then the `after` method will be called.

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

## Templates

It's pretty likely that you'll want to change templates based on the current Route, to do this, you can set a static `$templates` property on the Route class with an array of Templates.

```ts
import { AccountTemplate } from '../templates';
​
@Route('/account')
@Templates([AccountTemplate])
export class AccountRoute {
  constructor() {}
}
```