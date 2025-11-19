This class is responsible for replacing Discord.JS's EmbedBuilder with something compatibile with the [Translations API](https://github.com/eclairbakery/EclairBot/wiki/API:-Translations-API). Backwards compatibile with EmbedBuilder.

## Discord.JS dependencies
* APIEmbed
* APIEmbedField
* APIEmbedFooter
* EmbedAuthorOptions
* EmbedBuilder
* RestOrArray

## Internal dependencies
* PredefinedColors, RarelyUsedColors from src/util/color.js
* [Translations API](https://github.com/eclairbakery/EclairBot/wiki/API:-Translations-API)

## Methods
* setAuthor(author: EmbedAuthorOptions)
* setColor(color: PredefinedColors | RarelyUsedColors | `#${number | string}`)
* setDescription(desc: string)
* setTitle(title: string)
* setFields(...fields: RestOrArray<APIEmbedField>) 
* addFields(...fields: RestOrArray<APIEmbedField>)
* setFooter(footer: APIEmbedFooter)
* setImage(img: string)
* setThumbnail(img: string)
* setURL(url: string)
* setTimestamp(timestamp?: Date | number | null)
* toJSON()