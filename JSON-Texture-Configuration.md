# JSON Texture Configuration

*Dynamic Asset Generator* can be used to add or overwrite textures using JSON files. These files live in `assets/<namespace>/dynamic_assets_sources`, and can be placed under any namespace and within subfolders. Their general format is as follows:

```json
{
    "output_location" : "namespace:texture_path",
    "input" : {   }
}
```

The `output_location` is the location the output texture should be placed at. For instance, to override the default gold ingot texture, this would be `minecraft:items/gold_ingot`.

The `input` takes a texture source. These objects can take different forms, but all share the `source_type` field, which contains the id of the type of texture source described within.

## Example

A very simple working example of a texture configuration that replaces the gold ingot texture with the apple texture:

```json
{
    "output_location" : "minecraft:item/gold_ingot",
    "input" : {
        "source_type" : "dynamic_asset_generator:texture",
        "path" : "minecraft:item/apple"
    }
}
```