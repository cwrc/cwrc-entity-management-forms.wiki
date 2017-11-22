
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


## Relevant GitHUb Issues
* https://github.com/cwrc/CWRC-PublicEntityDialogs/issues/12
* https://github.com/cwrc/CWRC-PublicEntityDialogs/issues/2
