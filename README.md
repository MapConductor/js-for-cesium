# @mapconductor/js-for-cesium

The framework-independent half of the MapConductor Cesium provider:
provider, controller, overlay controllers and renderers, designs, view state and zoom/altitude conversion. UI bindings add only a map view on top:
`@mapconductor/vue-for-cesium` today, `react-for-cesium` later (see `../VUE_PORT.md`).

Moved out of react-for-cesium without behaviour changes (only `index.ts` and
the view-state file, which lost its React hook, differ). Until react-for-cesium is
switched over, the same code exists in both places: fix bugs in both.

Apps do not install this directly; it comes with the binding package.

```shell
npm run build   # tsup + style.css (Cesium's widget CSS)
npm test        # 7 node:test cases, no DOM needed
```
