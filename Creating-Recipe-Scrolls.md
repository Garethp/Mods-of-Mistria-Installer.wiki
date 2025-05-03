This section will explain how to make new crops using a modified version of data found in the game's fiddle file.


# Scroll Item
The first step is to make the item that will be the scroll.

```json
{
    "witchy_garden_scroll_bundle": {
        "overwrites_other_mod": false, 
        "name": "Witchy Garden Scroll Bundle",
        "description": "Use this scroll to unlock the crafting recipes for the Witchy Garden decor set!",
        "icon_sprite": "spr_ui_item_setscroll_witchygarden",
        "soulbound": true,
        "set_unlock": "witchy_garden_set",
        "tags": ["scroll", "blacklist_popup"],
        "value": {
            "store": 1000
        }
    }
}
```
This will create the consumable recipe scroll that will add your furniture set of choice to your recipe list.

* `name` The display name of the item. You may use a localization key here if you wish.
* `description` The items description. You may use a localization key here if you wish.
* `icon_sprite` The sprite of the item shown in the shop and inventory.
* `soulbound` Makes the item registerable, how it adds the recipes to your list.
* `set_unlock` The furniture tag that the scroll will unlock. Make sure it is unique to the specific furniture you want to unlock.
* `tags` The "scroll" tag marks it as a recipe scroll, and the "blacklist_popup" tag prevents the popup that occurs when you pick up a new item for the first time.
* `value` The cost of the scroll when buying from a store.

Place the item id ("witchy_garden_scroll_bundle") in your desired store file and you're good to go!
