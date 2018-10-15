# Writing in YAML
 YAML is a data creation language that is often used for configuration files. It uses whitespace (spaces and line breaks) in order to define the organization of information.
 To inspect the validity of your YAML before publishing, use an online tool such as [YAML Validator](https://codebeautify.org/yaml-validator) or [YAML Lint](http://www.yamllint.com/)

## Key-value pairs
Key value pairs can be thought of as a dictionary: every key (word) corresponds to a value (definition).
 ```yaml
key: value 1
key2: value 2
key 3: value 3 # keys can have spaces
12345: value 4 # keys can also be numbers
```

## Keys and whitespace

 It may help to think of YAML documents like a series of nested bullet-points:
 * Top-level information here
  * sub-point 1
    * sub-sub-point
  * sub-point 2
* Another top-level piece of information

 Similarly, data in YAML files is nested to indicate a hierarchy.

 ```yaml
412:
  address: 19 University Place, New York, NY
  location: 19 University Place
  help:
    text: Silver Center Office, 100 Washington Square East, Room LL7A
    phone: +1 212 998 2655
```

## Multi-line values
**(for use with Markdown especially)**

```yaml
body: |
  I can write arbitrary text here:
  Including [formatted markdown](https://guides.github.com/features/mastering-markdown/)!
  
  I can even write multiple lines.