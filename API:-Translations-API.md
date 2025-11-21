Translations API can customize all the texts made by the [ReplyEmbed](https://github.com/eclairbakery/EclairBot/wiki/Class:-ReplyEmbed) class. It is a successor of `cfg.customization` and able to customize texts not present in customization config.

## API Types & Interfaces
* TranslateableObject = {[key: string | number | symbol] : any} | any[];
* Translateable = TranslateableObject | string | number;
* ConfigTranslation = { input: string[] | string, output: string }

## API Functions
* **(internal)** translateString(what: string)
* **(internal)** translateObj<T extends TranslateableObject>(what: T): T
* **(alias: t)** function translate(what: Translateable): Translateable
* **(internal)** function translatePatternToRegex(input: string): RegExp