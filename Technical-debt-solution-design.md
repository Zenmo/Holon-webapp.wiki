## Datamodel to the backend - 10/12 days

![databasedingetje](https://user-images.githubusercontent.com/78690362/210593899-24e7279e-a4ec-4e9d-9d25-fe89fbad4126.png)


To discuss:
1. Generic solution for applying data manipulations from interactive inputs such as:
    1. Scaling all assets based on a grid connections
    2. Scaling specific assets based on ID 
2. Development environment for the AnyLogic model guys?

Solutions to couple to `cloudclient`? To implement edits on the datamodel?
- [Djantic](https://jordaneremieff.github.io/djantic/usage/) allows to use the `pydantic` logic of [exporting](https://jordaneremieff.github.io/djantic/usage/#exporting-model-data) models 
- Just basic serialization? `serialized_obj = serializers.serialize('json', [ obj, ])`


### Development environment

Features that could be useful:
1. A development environment that allows for relatively easy changes to the datamodel
1. Copy the production base to local
2. A generative way of building scenario's based on math (distributions, shares of, types, etc) 
3. A way of pushing locally developed model configurations
4. Ability to generate JSON files for local simulation with AL
5. If we implement a way of getting data (e.g. technical assumptions) from Django DB ahead of running AL, then it should be able to get that data from production locally
6. It should be possible to connect to intermediate steps of the model chain; e.g. contact an API endpoint for each of the services (economic, upscaling, etc.).

### Functional requirements
1. Ability to map interactive inputs to specific parts of the datamodel such as asset atributes
2. Filter functionality for mapping interactive inputs (conditionals)
3. The mapping should be able to balance attribute groups (total amount of cars is constant if technology share changes) 
4. One interactive input should be able to map to multiple filter-and-adjust steps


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



