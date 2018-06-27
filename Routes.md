The hyperbolé Router can be used to call functions when the URL changes. It exposes a few hyperbolé specific helper methods for the [hyperHtml-app](https://github.com/WebReflection/hyperHTML-app) package.

## Usage

You can add Routes to hyperbolé with the `route()` method.

```ts
hyperbole.route(Route)
```

## Path
All Routes require a static `$route` property to be set which should be a relative URL.

```ts
import { Hyperbole } from 'hyperbole';
​
const hyperbole = new Hyperbole();

export class AccountRoute {
  static $route = '/account';
  constructor() {}
}

hyperbole.route(AccountRoute);
```

## Before & After

The `before` and `after` methods of a Route should be async methods and will be called _before_ and _after_ a route has been rendered. Once the `before` method has been called an internal `hyperbole.update()` will be called which makes it the perfect time to set a different template.

```ts
import { Hyperbole } from 'hyperbole';
import { AccountTemplate } from '../templates';
​
const hyperbole = new Hyperbole();

export class AccountRoute {
  static $route = '/account';
  constructor() {}
  public async before() {
    hyperbole.template(AccountTemplate);
  }
  public async after() {
    // ...
  }
}
hyperbole.route(AccountRoute);
```