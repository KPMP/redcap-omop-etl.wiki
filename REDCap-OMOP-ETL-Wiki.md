# Datetime Transformation

## *Classmethod* datetime_transformation(inputdatetime, startingdatetime)

### Usage
Return a pseudorandom time by calculating the time duration between the input time and a preset time.

### Input Parameters
<dl>
  <dt>inputdatetime</dt>
  <dd>The datetime data we want to transform. Should be a <b><em>datetime.date</em></b> or a <b><em>datetime.datetime</em></b> object.</dd>
  <dt>startingdatetime</dt>
  <dd>A random date we set in the config file, as the starting time of the transformation, in <b><em>datetime.date</em></b> format.</dd>
</dl>

### Output
<dl>
  <dt>transformeddatetime</dt>
  <dd>The duration which equals to the difference between the <b><em>startingdatetime</em></b> and the <b><em>inputdatetime</em></b>, in <b><em>datetime.timedelta</em></b> format.</dd>
  <dt>granularity</dt>
  <dd>A <b><em>string</em></b> indicates the lowest level of the time unit of the <b><em>inputdatetime</em></b>.</dd>
</dl>