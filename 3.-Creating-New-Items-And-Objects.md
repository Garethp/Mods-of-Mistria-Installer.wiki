# New Items and Objects

Fields of Mistria supports adding brand new items and objects into Fields of Mistria. This page won't document the intricacies of what each type of item or object requires, it will provide an overall guide on how to add them using MOMI. For the most part, [the official documentation](https://github.com/NPC-Studio/fom-sdk/blob/main/CREATING_OBJECTS_AND_ITEMS.md) will hold true however there are some differences when doing it through MOMI.

## New Items

When creating a new item, you'll need to create a JSON file in the `items/` folder of your mod. Your item should follow this schema:

```json
{
  "item_id": {
    "overwrites_other_mod": false,
      ...
  }
}
```

Referring to the [official documentation](https://github.com/NPC-Studio/fom-sdk/blob/main/CREATING_OBJECTS_AND_ITEMS.md#adding-a-new-item) for adding items, there are two main differences to note:

1. You no longer define a `name` and a `data` field separately. Instead, your object key is used as the `name` field and anything inside it is used as the `data field.
2. MOMI requires that you specify a `overwrites_other_mod` field. While it doesn't change how MOMI functions at the moment it will later be used to help MOMI tell users if two mods conflict with each other. If you are defining your new item here, please set `overwrites_other_mod` to `false`. If you are overwriting another mods items, please set it to `true`.

## New Objects

When creating a new object, your file should go into the `objects/` folder with the following schema:

```json
{
  "object_id": {
    "category": "category",
    "overwrites_other_mod": false,
    "data": {
      ...
    }
  }
}
```

When looking at the [official documentation](https://github.com/NPC-Studio/fom-sdk/blob/main/CREATING_OBJECTS_AND_ITEMS.md#adding-a-new-object) the only differences to note are that, like new items, we don't specify a `name` field and we require `overwrites_other_mod` field. Unlike items, we do specify a `data` field.