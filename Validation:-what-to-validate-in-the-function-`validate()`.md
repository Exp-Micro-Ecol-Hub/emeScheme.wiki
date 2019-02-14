# Content

* [Format Conventions](#format-conventions)
* [Introduction](#introduction)
* [Structural / Formal validity](#structural--formal-validity)
* [Metadata Consistency within and between worksheets](#metadata-consistency-within-and-between-worksheets)
  * [Experiment](#experiment)
  * [Species](#species)
  * [Treatment](#treatment)
    * [&lt;== DataFileMetaData](#-datafilemetadata)
  * [Measurement](#measurement)
    * [&lt;== DataFileMetaData](#-datafilemetadata-1)
    * [&lt;== DataExtractionName](#-dataextractionname)
  * [DataExtraction](#dataextraction)
    * [&lt;== Measurement](#-measurement)
  * [DataFileMetaData](#datafilemetadata)
    * [&lt;== data file](#-data-file)
  * [data file](#data-file)
    * [&lt;== DataFileMetaData](#-datafilemetadata-2)
    * [&lt;== Treatment](#-treatment)
    * [&lt;== Measurement](#-measurement-1)
* [Other Validity Checks](#Other-Validity-Checks)
* [Validation result levels](#Validation-result-levels)

# Format Conventions
- `name` a column in a worksheet with the name `name` 
- `Sheet$column` the sheet is named 'sheet'
- "a certain value"
- `name()` a function in R
- [ ] : This still needs to be done
- [X] : Implemented in validate()

# Introduction
The validation report should report on the following aspects of the conformity of the metadata and it's consistency with the data files.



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
- [ ] if `type` == "datetime", `description` has contain format information ("ymd" in different orders for date, "hms" in different orders for time, and the combination of "ddd_ttt" or "dddttt" where ddd represents the date part and ttt represents the time part.

### <== data file
- [ ] `columnName` has to be in the data file `dataFileName`

## data file
- [ ] ranges of numeric columns
- [ ] values of text columns
- [ ] ???

### <== DataFileMetaData
- [ ] column names have to be in `DataFileName$columnName`

### <== Treatment
- [ ] the **values** in the column describing the treatment (i.e. treatment levels) have to be in the column `Treatment$treatmentLevel` of the corresponding `Treatment$parameter`

### <== Measurement
- [ ] type checks of `columnName` compared to `type`

# Other Validity Checks
- [ ] ???

# Validation result levels
- **error** this is an error based on structure, content, or consistency between metadata and / or data file(s) which will result in incorrect metadata. Examples will be missing metadata of treatment levels in the. **These need to be fixed before export!**
- **warning** a warning that inconsistencies were detected, but the metadata **can** be correct. **These should be checked before export!**
- **note** an information of an issue which can (or can not be) an error. This is a softer form of a **warning** but should also be looked at.