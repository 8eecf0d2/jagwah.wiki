Templates are an extension of hyperHTML.

## Usage
You can add Templates to Jagwah with the `Template()` method.

```ts
jagwah.Template(template);
```

## Naming

You can choose to optionally name Templates, this name will be returned in the `jagwah:template:register` event, using a kebab-cased version of the Templates class name is a Jagwah convention but not required.

```ts
@Template('navigation-template')
export class NavigationTemplate {}
```

## Binding
Templates can be bound to DOM elements (internally using the `hyperHTML.bind(...)`) method by setting a static `$selector` property on the Template class, it's recommended to bind on the `id` attribute.

`main.ts`
```ts
@Selector('#navigation')
export class NavigationTemplate {
  constructor() {}
  public render(render: Jagwah.Template.render) {
    return render`
      <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
      </nav>
    `;
  }
}
```

`index.html`
```html
<body>
  <div id="navigation"></div>
</body>
```

## HyperHTML

Jagwah provides access to some of hyperHTML's methods, if you'd like access to more you can should add the `hyperHtml` package as a dependency.

```ts
import { Jagwah } from 'jagwah';

Jagwah.bind(node);
Jagwah.wire(weakMap)`<tag/>`;
Jagwah.define('tag', ...)
```

For more information about how to use hyperHTML please [checkout the Documentation](https://viperhtml.js.org/hyperhtml/documentation).
