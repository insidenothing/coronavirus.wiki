# Run Links in Order - Starting from the oldest date first
## CACHE IDs HERE https://www.covid19math.net/apis.php
* Maryland - Supply Date and Format Used in the API Data
* Test File https://www.covid19math.net/zipcode.php?zip=21093
1. https://www.covid19math.net/zip.php?date=2020-06-19&date_formatted=total06_19_2020
2. https://www.covid19math.net/index.php?global_date=2020-06-19
* Florida - Supply Date and Cache ID
* Test File http://covid19math.net/zipcode.php?zip=33445
1. http://covid19math.net/apis.php?debug=25
2. https://www.covid19math.net/admin/florida_zip.php?global_date=2020-07-04&id=1112

* VDH - Supply Cache ID
* Test File https://www.covid19math.net/zipcode.php?zip=24018
1. Reload Cache https://www.covid19math.net/apis.php?refill=43&date=2020-07-26&url=https://data.virginia.gov/resource/8bkr-zfqv.json?report_date=2020-07-26T00:00:00.000
2. https://www.covid19math.net/Virginia/virginia_zip.php?id=2867&global_date=2020-07-06&run=1

* NY - Supply Date and Cache ID
* Test File https://www.covid19math.net/zipcode.php?zip=10023
1. https://www.covid19math.net/admin/new_york_zip.php?global_date=2020-07-16&id=1689


* MD Facilities - Supply 2 Cache IDs
* Test at https://www.covid19math.net/facilities_list.php
1. https://www.covid19math.net/admin/facilities.php?id=[api23]&id2=[api24]


# Various Cleanup SQL
* SELECT * FROM coronavirus_facility where zip_code = '0' order by Facility_Name
* update coronavirus_zip set change_percentage_time = ''