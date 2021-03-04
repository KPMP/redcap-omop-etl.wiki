# Datetime Transformation

## *Classmethod* datetime_transformation(inputdatetime, startingdatetime)

### Usage
Return a pseudorandom time by calculating the time duration between the input time and a preset time.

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

### Possible reference dates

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
We declare a random anchor date and assign a date in the patients’ clinical survey data as the reference date, and calculate the time duration between the anchor date and the reference date first. Then we use this date interval to create a time shift for all identifiable time data. In other words, all the reference dates will be shifted to the anchor date by this method. We think this approach to be the best because it enables an individual de-identification patient by patient, which could maximally avoid identity theft when a breach happens.

| Anchor_date             | Date_transform | Participant_dob | Sample_date             | Sample_date_transformed |
| :---------------------: | :------------: | :-------------: | :---------------------: | :---------------------: |
| 1920-01-01 00:00:00.000 | -19851         | 1974-05-08      | 2020-02-01 15:03:10.000 | 1965-09-26 15:03:10.000 |
| 1920-01-01 00:00:00.000 | -19851         | 1974-05-08      | 1974-05-08              | 1920-01-01              |

