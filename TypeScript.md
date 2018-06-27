hyperbolé provides a few Typescript specific things such as Decorators and Interfaces.

## Decorators

### @Provider

The `@Provider` decorator can be used to set the static `$provider` property used by Providers.

```ts
import { Provider } from 'hyperbole';
​
@Provider('$notif')
export class NotificationProvider {
  constructor() {}
  ...
}
```

### @Template

The `@Template` decorator can be used to set the static `$template` and optionally the `$selector` property used by Templates.

```ts
import { Template } from 'hyperbole';
​
@Template('notifications', '#notifications')
export class NotificationsTemplate {
  constructor() {}
  ...
}
```

### @Inject

The `@Inject` decorator can be used to set and append the static `$inject` property used by Providers, Templates and Routes.

```ts
import { Provider } from 'hyperbole';
​
export class AccountProvider {
  constructor(
    @Inject('$notif') private $notif: NotificationProvider
  ) {}
  ...
}
```

### @Selector

The `@Selector` decorator can be used to set the static `$selector` property used by Templates.

```ts
import { Selector } from 'hyperbole';
​
@Selector('#navigation')
export class NavigationTemplate {
  constructor() {}
  ...
}
```

### @Route

The `@Route` decorator can be used to set the static `$route` property used by Routes.

```ts
import { Route } from 'hyperbole';
​
@Route('/user/:id')
export class UserProfileRoute {
  constructor() {}
  ...
}
```