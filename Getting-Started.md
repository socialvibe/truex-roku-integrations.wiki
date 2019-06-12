## Adding TruexAdRenderer to your project

TruexAdRenderer for Roku is distributed as a [Brightscript](https://sdkdocs-archive.roku.com/BrightScript-Language-Reference_3737186.html) [ComponentLibrary](https://sdkdocs-archive.roku.com/ComponentLibrary_4260843.html). Adding it to your SceneGraph project is as easy as declaring a `ComponentLibrary` element, like so:

```
<ComponentLibrary
    id="TruexAdRendererLib"
    uri="http://s3.amazonaws.com/ctv.truex.com/develop/TruexAdRenderer-Roku-v1.0.1.pkg"/>
````

Since `ComponentLibraries` are loaded on the fly, you'll want to track the `loadStatus` of the library [when your Channel starts up](https://github.com/socialvibe/truex-roku-google-ad-manager-reference-app/blob/master/components/MainScene.brs#L24) so you'll know when it's ready to use.


## Next Steps


### Integration Example

You can see a working example [here](https://github.com/socialvibe/truex-roku-google-ad-manager-reference-app). This example uses the [Google Ad Manager DAI SDK](https://developers.google.com/interactive-media-ads/docs/sdks/roku) to wrangle ad requests.

### Integration Documentation

For a more complete outline of the integration process please refer to the [integration steps](https://github.com/socialvibe/truex-roku-google-ad-manager-reference-app#steps) included in the reference app described above.