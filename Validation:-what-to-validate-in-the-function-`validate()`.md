The validation report should report on the following aspects of the conformity of the metadata and it's consistency with the data files.

- [ ] : TODO
- [X] : Done


# Structural / Formal validity

- [X] Format correct
- [X] Names correct
- [X] All Sheets present
- [X] `type`: conversion from `character` to specified type possible
- [X] `suggestedValues` check if values are in `suggestedValues`
- [X] `allowedValues` check if values are in allowedValues

# Metadata Consistency within and between worksheets

## Experiment
- [ ] ???

## Species

- [X] `name` in species database and report score (using `taxize::gnr_resolve()`)

## Treatment

- [ ] ???

### <== DataFileMetaData

- [ ] `Treatment$parameter` is in `DataFileMetaData$mappingColumn`

## Measurement

- [ ] `name` is unique
- [ ] `measuredFrom` is "raw", "NA" or in `name`

### <== DataFileMetaData

- [ ] `Measurement$variable` is in `DataFileMetaData$mappingColumn`

### <== DataExtractionName

- [ ] `dataExtractionName` is "none", "NA", or in `DataExtraction$name`

## DataExtraction

- [ ] `name` is unique

### <== Measurement

- [ ] `name` is in `Measurement$dataExtractionName`

## DataFileMetaData

- [X] `dataFileName` exists
- [ ] `columnData` is in the 'allowedValues`
- [ ] if `columnData` == "Measurement", `mappingColumn` has to be in `Measurement$name`
- [ ] if `columnData` == "Treatment", `mappingColumn` has to be in `Treatment$name`

# Other aspects