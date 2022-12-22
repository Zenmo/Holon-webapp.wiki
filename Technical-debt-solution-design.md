## Datamodel to the backend - 10/12 days

To discuss:
1. Generic solution for applying data manipulations from interactive inputs such as:
    1. Scaling all assets based on a grid connections
    2. Scaling specific assets based on ID 
2. Development environment for the AnyLogic model guys?

Solutions to couple to `cloudclient`? To implement edits on the datamodel?
- [Djantic](https://jordaneremieff.github.io/djantic/usage/) allows to use the `pydantic` logic of [exporting](https://jordaneremieff.github.io/djantic/usage/#exporting-model-data) models 
- Just basic serialization? `serialized_obj = serializers.serialize('json', [ obj, ])`


## Add tests - 4 days

## Clean up economic module - 3 days

## Configs through the CMS instead of yamls - 3 days
Overview:  
1. cloudclient api config (contains API key and the server url)
2. cloudclient experiment config (model version, parameters, etc)
3. economic config (does not completely exist, some values are hardcoded; but contains querries)
4. upscaling config (contains queries and mapping of variables)


## Caching - 3 days

## Clean up pepe - 2 days

## Small bug fixes - 2 days

## Combine queries ETM - 1 day



