# Blueprint Script View

**It is an experimental feature.** Run custom script.

## Commandline options

use `--view=script` to enable.

## Create an external script

Please check the file [tests/bp_example.py](../blob/master/tests/bp_example.py)

### Configurations

It uses user config. To add above example:

```json
{
  "BlueprintScriptView": {
    "actions": {
      "my": "tests:bp_example:my_blueprint_script_function"
    }
  }
}
```

### Run an external script

With above config, you have an action named `my`, and it will run the function `my_blueprint_script_function`.

![image](_static/blueprint-script.png)
