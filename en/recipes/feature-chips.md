# Add feature chips to cards

Product cards can show up to three short features under the price, such as "Sugar free" or "Organic cotton". Each feature is one product tag.

## Turn it on

1. In the editor, open **Theme settings** › **Product cards**.
2. Set **Feature chips** to **From product tags**.
3. Leave **Tag prefix** as `tag__feature_`.

## Tag a product

1. Open the product in the admin and add a tag:
   - `tag__feature_Sugar free`: the theme picks the icon.
   - `tag__feature_leaf:Organic cotton`: with the leaf icon.
2. Save and reload your store.

The store passes only tags that start with `tag__` to the theme, which is why the prefix starts that way.

## Icons

Put one of these names before the colon:

| Name | Icon |
| --- | --- |
| `asterisk-flower` | Sparkle |
| `leaf` | Leaf |
| `check` | Check mark |
| `shield` | Shield |
| `four-petal` | Clover |
| `heart` | Heart |
| `sun` | Sun |
| `spiral` | Spiral |
| `star` | Star |
| `droplet` | Droplet |
| `twinkle` | Twinkle |
| `snowflake` | Snowflake |
| `feather` | Feather |
| `flame` | Flame |

A name that isn't in the list becomes part of the text.
