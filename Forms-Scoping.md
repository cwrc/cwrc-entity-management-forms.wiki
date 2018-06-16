
# CWRC Dialogs

## Additional documentation

MyBalsamiq Mockups: https://cwrc.mybalsamiq.com/projects/namedentitiespopupsredesign/grid 

Entity mappings: https://docs.google.com/spreadsheets/d/1Zq2okZkO2BBhspuORZSRgicZdxUhidQzMf5wnwD9DiQ/edit#gid=0

TEI templates:
* https://github.com/cwrc/CWRC-Schema/blob/master/templates/person_entity_TEI_template.xml
* https://github.com/cwrc/CWRC-Schema/blob/master/templates/organization_entity_TEI_template.xml
* https://github.com/cwrc/CWRC-Schema/blob/master/templates/place_entity_TEI_template.xml

## API Documentation

The Dialogs will need to make calls to online API to create new entities: you can make a POST request that will save chunk of XML into Fedora object (can re-use from previous dialogs). 

API Documentation: https://github.com/cwrc/cwrc_entities#entities
Absolute URL for test: https://cwrc-dev-05.srv.ualberta.ca

![Entity API example](https://user-images.githubusercontent.com/6600070/30705622-2a426da4-9eb3-11e7-9704-7e887adcd379.png)

* hope to have a configurable parameter passed through
    * this is the only way we could have both a test and a production environment
    * the current CWRC-Writer integration Drupal module passes configuration information to CWRC-Writer and the CWRC-Dialogs as described at a high-level here: https://github.com/cwrc/islandora_cwrc_writer#touchpoints-between-cwrc-writer-javascript-and-islandora-cwrcislandora_cwrc_writer-drupal-module
    * Jeff believes that the current config parameters need to be reviewed for compatibility with the new approach

* Dialog also needs to be able to load an existing entity and allow for editing of it.
* Will need to build this into the CWRC interface: that will be DE or Drupal programmer.

 ## Project selection

For entity creation:

* {server_name}/{base_path}/{collection_pid}/manage/overview/ingest
    * where {base_path} is "islandora/object/"
E.g. http://beta.cwrc.ca/islandora/object/cwrc%3AorganizationEntityCollection/manage/overview/ingest

Proposal for defining a list of collections:

* add to an module admin interface

* Options for how the list is communicated to the CWRC-Writer:
[ ] API endpoint called by CWRC-Writer (JSON response)
[ ] Part of the config passed to CWRC-Writer during initialization, for example as part of link

* Contents e.g.,

`{`
`"entities": {`
  `"person": {`
    `"collections": [`
      `{"CWRC": "PID"},`
      `{"Orlando": "PID"},`
      `{"label": "collection_id"}`
      `]`
    `}`
  `}`
`}`

## Reuse

The primary purpose of the entity management forms is to allow us to create TEI entities within CWRC.
In addition to this, the forms should be built with reuse in mind. This means that the code in this repository should be structured and developed such that external developers could take it and implement it in a different environment with little to no changes to the front end of the forms and custom built back end to connect the forms to their storage. 

The premise is that the forms should facilitate the creation of valid TEI documents moulded on the model of the entity templates referenced at the top of this wiki, pieced together from the user input provided in the form fields and employing the xpaths specified in the [entity mappings](https://docs.google.com/spreadsheets/d/1Zq2okZkO2BBhspuORZSRgicZdxUhidQzMf5wnwD9DiQ/edit#gid=0) document.

Since TEI is the standard DH encoding schema and the entity templates we put together are conformant with community practice (as attested by J. Cumming's endorsement of them) it is likely that other adopters of CWRC-Writer would be interesting in hooking the forms to their internal storage system, hence the need to make sure that people would be able to plug the forms on top of a different storage with as little modifications to the code as possible. 


 
## Relevant GitHUb Issues
* https://github.com/cwrc/CWRC-PublicEntityDialogs/issues/12
* https://github.com/cwrc/CWRC-PublicEntityDialogs/issues/2
