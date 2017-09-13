# SiteBreadcrumb control

This control returns a breadcrumb based on the current location.

![SiteBreadcrumb component output](./assets/SiteBreadcrumb.png)
![Hover over an item](./assets/SiteBreadcrumb-selected.png)

## How to use this control in your solutions

1. Check that you installed the `@sharepoint/dev-controls` dependency. Check out The [getting started](./Getting-started) page for more information about installing the dependency.
2. Import the following modules to your component:

```TypeScript
import { SiteBreadcrumb } from "@sharePoint/dev-controls-react/lib/SiteBreadcrumb";
```

3. Use the file type icon component in your code as follows:

```TypeScript
<SiteBreadcrumb context={this.props.context} />
```

## Implementation

The SiteBreadcrumb control can be configured with the following properties:

| Property | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| context | WebPartContext OR ApplicationCustomizerContext | yes | Pass the context of your web part or application customizer extension. |