Wrapper for the awesome hyperHtml renderer written in Typescript.

### Getting Started

Install with yarn or npm​

```bash
yarn add hyperbole
```

Import and start using

```ts
import { Hyperbole } from 'hyperbole';
​
const hyperbole = new Hyperbole();
hyperbole.provider(...);
hyperbole.template(...);
...
hyperbole.start();
```


### Overview

hyperbolé is a small wrapper for hyperHTML and a couple other tools, it feels a bit like "native" AngularJs and for the most part get's out of the way and lets you write web applications however you want.

### Example

Below is the a really simple example of hyperbolé, it uses a single Template without Providers or Routes.

`main.ts`
```ts
import { Hyperbole, Selector } from 'hyperbole';
​
const hyperbole = new Hyperbole();
​
@Template('hello-world')
@Selector('#hello-world')
class HelloWorldTemplate {
    constructor(
        private render: Hyperbole.template.render
    ) {
        return render`
            <h1>Hello World</h1>
        `
    }
}
​
hyperbole.template(HelloWorldTemplate);
​
hyperbole.start();
```

`index.html`
```html
<body>
    <div id="hello-world"></div>
</body>
```
