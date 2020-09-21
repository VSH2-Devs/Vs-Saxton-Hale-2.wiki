# Intro
Created as a less convoluted and more performant alternative to `KeyValues`, `ConfigMap` allows a VSH2 addon or boss developer to have FF2-like flexibility and ease-of-use without the hassle and headache from the `KeyValues` API. Let's get started!

# API & Examples
Firstly, `ConfigMap` can only be used on text files, which is what we first use to construct a `ConfigMap` root handle:
```c
ConfigMap cfg = ConfigMap("configs/my_config.cfg");
```
**Note**: the `sourcemod` folder is ALWAYS the root directory here.

```c
ConfigMap ConfigMap(const char[] filename);
```

Let's assume `my_config.cfg` has the following config data within it:
```ini
"root" {
    "kv1": "value"
    "subsection": {
        "subkey": "subvalue"
    }
}
```

**WARNING: `cfg` can be `null` if the file wasn't found or something went wrong during parsing.**


## Accessing Data
### Grabbing Values
`ConfigMap` ONLY stores values as strings, these strings can be converted to `int` or `float` but are only stored as strings.
Let's try to get the value of key `"kv1"` which will be a string value of `"value"`.

The best practices of doing this is using a dynamic character array, we first retrieve the size of the value, create the array, then populate the array.

```c
int value_len = cfg.GetSize("root.kv1");
char[] value_str = new char[value_len];
if( cfg.Get("root.kv1", value_str, value_len) > 0 ) {
    PrintToServer("%s", value_str);
}
```
The method `GetSize`
```c
int GetSize(const char[] key_path);
```
ALWAYS returns the length of the string value + 1 to account for the NULL terminator.


The method `Get`
```c
int Get(const char[] key_path, char[] buffer, int buf_size);
```
returns the number of characters written.

You probably noticed that to get `"value"`, we added a dot between "root" and "kv1", this is because `ConfigMap` let's you directly traverse sections to a specific key by using Python-style dot pathing.

**WARNING: if you have a key that uses a dot in it (like a URL or something), you must access it by using `\.` or you glitch/mistraverse the pathing.**

### Grabbing Subsections
The Python-style pathing makes for great convenience over `KeyValues` but sometimes you don't want to always have to traverse section after section within a single, hardcoded string. To save on this and save on the overhead of iterating subsections, you can also conveniently grab a subsection! Let's grab the `"subsection"` subsection in the next example:
```c
ConfigMap GetSection(const char[] key_path);

...

ConfigMap subsection = cfg.GetSection("root.subsection");
```
* **Note**: it's a good idea to check if a grabbed subsection is `null`.
* **WARNING: DO NOT INDIVIDUALLY DELETE OR DESTROY THE SUBSECTIONS.**

By grabbing `subsection`, we easily access the value of `"subkey"` without too much overhead. Even though the overhead is less than that of `KeyValues`, it's good not to unnecessarily induce it.

### Checking Value Types
Sometimes we don't always know if a key is storing a section or a value or perhaps we want to allow the flexibility that a key could possibly _be_ either of those two. `ConfigMap` allows a developer to check the type of a key by using `GetKeyValType`.

```c
KeyValType GetKeyValType(const char[] key_path);
```

`GetKeyValType` returns 3 possible values within this enum:
```c
enum KeyValType {
	KeyValType_Null,
	KeyValType_Section,
	KeyValType_Value,
};
```

`KeyValType_Null` is only returned if the `ConfigMap` object is `null`, the key wasn't found, or there was a general failure. Otherwise, you will get whether the type is a Section or Value. Here's an example:

```c
switch( cfg.GetKeyValType(str_key) ) {
    case KeyValType_Value: {
        /// do something with string value.
    }
    case KeyValType_Section: {
        /// do something with section.
    }
    default: {
        /// handle null key!
    }
}
```

### Converting to `int` & `float`
