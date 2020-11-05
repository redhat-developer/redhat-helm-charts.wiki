## Introduction
OCP 4.4 introduced native support for Helm Charts including a UI experience in OpenShift Developer Console to install and manage charts. 

Release of OCP 4.6 will enhance the Helm experience further more in Developer Console by introducing dynamic form generation in chart installation using values schema.

A chart maintainer can define a schema in `values.schema.json` file to enable dynamic form chart installation experience in console. A schema is represented as a [JSON Schema](https://json-schema.org/). It might look something like this:   

```json
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "properties": {
    "image": {
      "description": "Container Image",
      "properties": {
        "repo": {
          "type": "string"
        },
        "tag": {
          "type": "string"
        }
      },
      "type": "object"
    },
    "name": {
      "description": "Service name",
      "type": "string"
    },
    "port": {
      "description": "Port",
      "minimum": 0,
      "type": "integer"
    },
    "protocol": {
      "type": "string"
    }
  },
  "required": [
    "protocol",
    "port"
  ],
  "title": "Values",
  "type": "object"
}
```


## Framework
Developer Console uses [react-jsonschema-form](https://react-jsonschema-form.readthedocs.io/en/latest/) framework along with some custom implementation to generate dynamic forms based on valid JSON Schema.

* This library partially supports [inline schema definition dereferencing](http://json-schema.org/draft/2019-09/json-schema-core.html#ref), but it only supports local definition referencing. 
* The value in the $ref keyword should be a [JSON Pointer](https://tools.ietf.org/html/rfc6901) in URI fragment identifier format.
* [Live playground](https://rjsf-team.github.io/react-jsonschema-form/) can be used to test the dynamic form generation experience on a basic level using valid JSON Schema.
  * Note: This is just for initial testing. The UX would be totally different from what you actually see on Developer Console.



## Tips to craft good Helm Chart schemas

* Convert values.yaml of the chart to valid JSON.
* Use [JSON Schema Generator tool](https://jsonschema.net/home) to generate JSONSchema from chart value JSON.
* Currently we do not fully support `anyOf` schema in form generation.
  * From the settings in [JSON Schema Generator tool](https://jsonschema.net/home), select `First (single achema)` from `Array validation` dropdown.
* Use `default` property in the schema to provide default value for the form field.
  * Example Schema using `default` - 
    ```js
    {
      "$id": "#/properties/replicaCount",
      "type": "integer",
      "title": "Replica Count",
      "description": "Number of replicas needed in the deployment.",
      "default": 1,
    }
    ```
* Example property of the schema is not used in the form rendering in any way.
* Use local definition referencing in the schema to reuse commonly used field schemas.
  * Example schema using referencing - 
  ```json
  {
    "definitions": {
      "address": {
        "type": "object",
        "properties": {
          "street_address": { "type": "string" },
          "city": { "type": "string" },
          "state": { "type": "string" }
        },
        "required": ["street_address", "city", "state"]
      }
    },
    "type": "object",
    "properties": {
      "billing_address": { "$ref": "#/definitions/address" },
      "shipping_address": { "$ref": "#/definitions/address" }
    }
  }
  ```

* `title` property of the schema is used to label the form field.
* `description` property of the schema is used to provide help text for the form field.
  * Example of properly defined `title` and `description`
  ```json
  "replicaCount": {
    "default": 1,
    "description": "Define number of nodejs pods running",
    "title": "Replica Count",
    "type": "integer"
  }
  ```
  ![Screenshot from 2020-08-27 16-50-35](https://user-images.githubusercontent.com/6041994/91436656-27d8c200-e886-11ea-9ffa-7d182748f95e.png)

* Schema type of `object` can be rendered in the form in an expand collapse section to introduce hierarchy into the nested form fields and to keep the form more readable and compact.
  * The `object` schema is rendered in expand collapse only if it contains `title` and `description` properties.
  * Note: Do not add `title` and `description` properties in the root schema to avoid having the intial form load up in expand collapse section.
  * Example of expand collapse section of form - 
  
  Collapsed - 
  ![Screenshot from 2020-08-27 16-51-13](https://user-images.githubusercontent.com/6041994/91436849-8a31c280-e886-11ea-96eb-9a70915d80e3.png)
  
  Expanded -
  ![Screenshot from 2020-08-27 16-52-03](https://user-images.githubusercontent.com/6041994/91436852-8d2cb300-e886-11ea-98e2-238478362062.png)
* `required` property of the schema can be used to define custom order of form fields.
  * All the required properties in a schema are given more priority and are rendered before optional properties in the form.
  * The order of properties in the `required` array itself is maintained while rendering corresponding form fields in the form and can be used to render important form fields first in the form.
* `type` of property of the schema is used to validate the form values entered by user.


### Sample chart installation experience in Developer Console

![Peek 2020-08-27 17-03](https://user-images.githubusercontent.com/6041994/91437514-a5e99880-e887-11ea-8a20-523fe2d18f9f.gif)


### Quick Links:
* [Schema files in Helm Chart](https://helm.sh/docs/topics/charts/#schema-files)
* [react-jsonschema-form](https://react-jsonschema-form.readthedocs.io/en/latest/)
* [Live playground for react-jsonschema-form](https://rjsf-team.github.io/react-jsonschema-form/)
* [JSON Schema Generator tool](https://jsonschema.net/home)
* [Helm Schema Generator](https://github.com/karuppiah7890/helm-schema-gen)
* [Example chart nodejs-ex-k](https://github.com/redhat-developer/redhat-helm-charts/tree/master/alpha/nodejs-ex-k)