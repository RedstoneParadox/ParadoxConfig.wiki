### Creating the Config Class

(You can find the full example [here](https://github.com/RedstoneParadox/paradox-config/blob/master/src/main/java/redstoneparadox/paradoxconfig/example/MyConfig.kt))

To setup your config, you will first need to create an `object` that extends `RootConfigCategory`. You will need to pass the name of the config file to the superclass constructor. You will also need to override the `serializer` and `deserializer` `val`s to provide implementations of `ConfigSerializer` and `ConfigDeserializer`, respectively. ParadoxConfig comes with Jankson-based implementations if you have Jankson as a dependency; otherwise, you will need to make your own.

```kotlin
object MyConfig: RootConfigCategory("foo.json5") {
    override val serializer: ConfigSerializer = JanksonConfigSerializer()
    override val deserializer: ConfigDeserializer = JanksonConfigDeserializer()
}
```

### Setting up loading and saving

Next you will need to go `fabric.mod.json` and add the `pconfig` key with an array containing all the classpaths of your config classes (in case you want to have more than one).

```json
  "custom": {
    "pconfig": ["mod.config.package.MyConfig"]
  }
```

After this, you should be able to run the game and ParadoxConfig will create your config file.

### Adding Options

ParadoxConfig uses Kotlin delegates to provide option functionality. To create an option delegate, simply call the `option` method in your config class and pass a default value, option key, and a comment if you wish. If your option holds a numeric value, you can additionally pass a range after the default option to limit values to that range.

```kotlin
object MyConfig: RootConfigCategory("foo.json5") {
    override val serializer: ConfigSerializer = JanksonConfigSerializer()
    override val deserializer: ConfigDeserializer = JanksonConfigDeserializer()

    var bool: Boolean by option(true, "bool")

    var number: Long by option(1L, "int")

    // Fun fact, this calls a different overload of the option function
    var ranged: Long by option(1L, 1L..3L, "ranged")

    // So does this.
    var fruits: MutableList<String> by option(mutableListOf("pear", "apple", "orange", "tomato"), "fruits")

    // And so does this.
    var dictionary: HashMap<String, Long> by option(hashMapOf("one" to 1L, "two" to 2L, "three" to 3L), "dictionary")
}
```

If you're using Jankson, your config file should now look like this:

```json5
{ 
	//  [Values: true/false]
	"bool": true,
	//  [Keys: any string, Values: any number]
	"dictionary": { 
		"two": 2,
		"three": 3,
		"one": 1
	},
	//  [Collection of any string]
	"option": [ 
		"pear",
		"apple",
		"orange",
		"tomato"
	],
	//  [Values: any number]
	"int": 1,
	//  [Values: any number in 1..3]
	"ranged": 1
}
```

### Subcategories

Adding a subcategory involved creating an inner `object` class of your `RootConfigCategory` that extends `ConfigCategory`.

```kotlin
object MyConfig: RootConfigCategory("myconfig.json5") {

    // ...

    object Greetings: ConfigCategory("my_sub_category", "A Bunch of Greetings!") {
        var english: MutableList<String> by option(mutableListOf("Hi!", "Hey!"), "english")
        var spanish: MutableList<String> by option(mutableListOf("Hola!"), "spanish")
    }
}
```

After running the game, your config file should now have a subcategory:

```json5
{ 
        // ...

	// A Bunch of Greetings!
	"my_sub_category": { 
		//  [Collection of any string]
		"english": [ 
			"Hi!",
			"Hey!"
		],
		//  [Collection of any string]
		"spanish": [ 
			"Hola!"
		]
	}
}
```