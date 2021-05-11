# Datetime Transformation

## *Classmethod* datetime_transformation(inputdatetime, startingdatetime)

### Usage
Return a shifted, de-identified time by calculating the time duration between the input time and a preset time.

### Input Parameters
<dl>
  <dt>inputdatetime</dt>
  <dd>The datetime data we want to transform. Should be a <b><em>datetime.date</em></b> or a <b><em>datetime.datetime</em></b> object. Note: We will have all of the following types (date, datetime, datetime with seconds, year, month+year (two combined fields))</dd>
  <dt>startingdatetime</dt>
  <dd>A reference date from the participant record that we define, as the starting time of the transformation, in <b><em>datetime.datetime</em></b> format.</dd>
</dl>

### Output
<dl>
  <dt>transformeddatetime</dt>
  <dd>The duration which equals to the difference between the <b><em>startingdatetime</em></b> and the <b><em>inputdatetime</em></b>, in <b><em>datetime.timedelta</em></b> format.</dd>
  <dt>granularity</dt>
  <dd>A <b><em>string</em></b> indicates the lowest level of the time unit of the <b><em>inputdatetime</em></b>.</dd>
</dl>

### Possible reference dates considered

<dl>
<dt>Birth date (issue: could imply something about age, bonus: allows for shifting in ehr without crosswalk)</dt>
<dt>Consent date (issue: participant could be re-consented if lag between)</dt>
<dt>Biopsy date (issue: cannot shift dates for non-biopsied participants)</dt>
<dt>Add a datetime to the new_participant form that gets set on first open, has no meaning. If we could include in data lake then ehr could also use but could be point of data leak.</dt>
<dt>Use the latest timestamp that we begin the etl with. Pros: 1. This time will be late than anytime stored in the datalake, which is easier to process (timedelta calculation only support a later time subtracting the earlier one) 2. It won't tell the invader anything if data leak.</dt>
</dl>

When shifting years there is a risk to exposing info about the date shift. 

Options:
interval = (actual date Y - ref X)
shifted dates = produce interval, shift dates by interval

### Method Description
We declare a random anchor date to be used for all participants. We then assign a specific date field in the patients’ clinical survey data as the reference date. Currently in the below examples we are using the birth date. The same reference date field (birth date) is used for all participants. For each participant we calculate the time duration between the anchor date and the reference date and this value is used as the transform (date shift) for all dates/times for that participant.  

This approach enables a repeatable individual de-identification patient by patient. All date/datetimes keep the same level of precision as when originally collected.

Examples:

| Anchor_date             | Date_transform | Participant_dob | Sample_date             | Sample_date_transformed | Date type               |
| :---------------------: | :------------: | :-------------: | :---------------------: | :---------------------: | :---------------------: |
| 1920-01-01 00:00:00.000 | -19851         | 1974-05-08      | 2020-02-01 15:03:10.000 | 1965-09-26 15:03:10.000 |DateTimeSeconds          |
| 1920-01-01 00:00:00.000 | -19851         | 1974-05-08      | 1974-05-08              | 1920-01-01              |Date                     |
| 1920-01-01 00:00:00.000 | -19851         | 1974-05-08      | 2019-10-04 16:54        | 1987-05-25 16:54        |DateTime                 |
| 1920-01-01 00:00:00.000 | -19851         | 1974-05-08      | 2017                    | 1964                    |DateYear                 |

More examples for each date time (Year, Date, Datetime, DatetimeSeconds) with an anchor date of 1920-01-01:

Example A, reference date of 1956-03-01:
| Type           | Original_value        | Transformed_value   |
| :------------: | :-------------------: | :-----------------: |
| Date           | 1956-03-01            | 1920-01-01          |
| Year           | 2017                  | 1981                |
| Date           | 2019-01-01            | 1982-11-02          |
| Datetime       | 2019-04-02 08:43      | 1983-02-01 08:43    |
| DateimeSeconds | 2019-08-03 09:27:22   | 1983-06-04 09:27:22 |

Example B, reference date of 1972-02-05:
| Type           | Original_value        | Transformed_value   |
| :------------: | :-------------------: | :-----------------: |
| Date           | 1972-02-05            | 1920-01-01          |
| Year           | 2017                  | 1964                |
| Date           | 2014-03-05            | 1962-01-29          |
| Datetime       | 2019-05-15 10:56      | 1967-04-10 10:56    |
| DateimeSeconds | 2019-05-21 09:58:14   | 1967-04-16 09:58:14 |

Risks: TBD
