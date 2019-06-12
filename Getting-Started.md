## Getting started with true[X] on Roku

In order to support interactive ads on Roku, true[X] has created a renderer component library that can renderer true[X] ads natively, which interfaces with a hosting channel, as well as its existing ad server and content delivery mechanism (e.g. SSAI).

With this library, the host player channel can defer to the TruexAdRenderer when it is required to display a true[X] ad.

## Adding TruexAdRenderer to your project

TruexAdRenderer for Roku is distributed as a [Brightscript](https://sdkdocs-archive.roku.com/BrightScript-Language-Reference_3737186.html) [ComponentLibrary](https://sdkdocs-archive.roku.com/ComponentLibrary_4260843.html). Adding it to your SceneGraph project is as easy as declaring a `ComponentLibrary` element, like so:

```
<ComponentLibrary
    id="TruexAdRendererLib"
    uri="http://s3.amazonaws.com/ctv.truex.com/develop/TruexAdRenderer-Roku-v1.pkg"/>
````

Since `ComponentLibraries` are loaded on the fly, you'll want to track the `loadStatus` of the library [when your Channel starts up](https://github.com/socialvibe/truex-roku-google-ad-manager-reference-app/blob/master/components/MainScene.brs#L24) so you'll know when it's ready to use.


## Next Steps

### Integration Documentation

The [TruexAdRenderer-Roku Documentation](https://github.com/socialvibe/truex-roku-integrations/blob/develop/DOCS.md) outlines how to use the TruexAdRenderer, including supported input and output events.

### Google Ad Manager (GAM) IMA SDK Integration Example

[This repo contains a fully working example](https://github.com/socialvibe/truex-roku-google-ad-manager-reference-app) of a true[X] integration using the Google Ad Manager (GAM) IMA SDK.
