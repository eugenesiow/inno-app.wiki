# Digital Agenda Key Indicators 
[Original Source](http://digital-agenda-data.eu/datasets/digital_agenda_scoreboard_key_indicators) | [On Web Observatory](http://webobservatory.soton.ac.uk/wo/dataset#565c7d25bc59603e647a8b21)

On the Web Observatory, the dataset is represented in relational tables and can be queried by SQL. The design/schema of the data is as follows.

### Tables
* breakdown
* breakdown_groups
* geo
* indicator_groups
* indicators
* observations
* unitmeasure

### Table Schema

Each tables schema is described as follows:

```javascript
describe breakdown;
+------------+-------------+------+-----+---------+----------------+
| Field      | Type        | Null | Key | Default | Extra          |
+------------+-------------+------+-----+---------+----------------+
| id         | int(11)     | NO   | PRI | NULL    | auto_increment |
| breakdown  | text        | YES  |     | NULL    |                |
| label      | text        | YES  |     | NULL    |                |
| altLabel   | text        | YES  |     | NULL    |                |
| membership | text        | YES  |     | NULL    |                |
| definition | text        | YES  |     | NULL    |                |
| notation   | varchar(32) | YES  |     | NULL    |                |
+------------+-------------+------+-----+---------+----------------+
```

```javascript
describe breakdown_groups;
+-----------------+-------------+------+-----+---------+----------------+
| Field           | Type        | Null | Key | Default | Extra          |
+-----------------+-------------+------+-----+---------+----------------+
| id              | int(11)     | NO   | PRI | NULL    | auto_increment |
| breakdown_group | text        | YES  |     | NULL    |                |
| label           | text        | YES  |     | NULL    |                |
| altLabel        | text        | YES  |     | NULL    |                |
| definition      | text        | YES  |     | NULL    |                |
| notation        | varchar(32) | YES  |     | NULL    |                |
+-----------------+-------------+------+-----+---------+----------------+
```

```javascript
describe geo;
+----------+-------------+------+-----+---------+----------------+
| Field    | Type        | Null | Key | Default | Extra          |
+----------+-------------+------+-----+---------+----------------+
| id       | int(11)     | NO   | PRI | NULL    | auto_increment |
| geo      | text        | YES  |     | NULL    |                |
| label    | text        | YES  |     | NULL    |                |
| notation | varchar(32) | YES  |     | NULL    |                |
+----------+-------------+------+-----+---------+----------------+
```

```javascript
describe indicator_groups;
+-----------------+-------------+------+-----+---------+----------------+
| Field           | Type        | Null | Key | Default | Extra          |
+-----------------+-------------+------+-----+---------+----------------+
| id              | int(11)     | NO   | PRI | NULL    | auto_increment |
| indicator_group | text        | YES  |     | NULL    |                |
| label           | text        | YES  |     | NULL    |                |
| notation        | varchar(64) | YES  |     | NULL    |                |
+-----------------+-------------+------+-----+---------+----------------+
```

```javascript
describe indicators;
+------------+-------------+------+-----+---------+----------------+
| Field      | Type        | Null | Key | Default | Extra          |
+------------+-------------+------+-----+---------+----------------+
| id         | int(11)     | NO   | PRI | NULL    | auto_increment |
| indicator  | text        | YES  |     | NULL    |                |
| label      | text        | YES  |     | NULL    |                |
| altLabel   | text        | YES  |     | NULL    |                |
| membership | text        | YES  |     | NULL    |                |
| source     | text        | YES  |     | NULL    |                |
| definition | text        | YES  |     | NULL    |                |
| notation   | varchar(64) | YES  |     | NULL    |                |
+------------+-------------+------+-----+---------+----------------+
```

```javascript
describe observations;
+--------------+-------------+------+-----+---------+----------------+
| Field        | Type        | Null | Key | Default | Extra          |
+--------------+-------------+------+-----+---------+----------------+
| id           | int(11)     | NO   | PRI | NULL    | auto_increment |
| observation  | text        | YES  |     | NULL    |                |
| time_period  | int(11)     | YES  |     | NULL    |                |
| ref_area     | varchar(32) | YES  |     | NULL    |                |
| indicator    | varchar(32) | YES  |     | NULL    |                |
| breakdown    | varchar(64) | YES  |     | NULL    |                |
| unit_measure | varchar(32) | YES  |     | NULL    |                |
| value        | double      | YES  |     | NULL    |                |
| flag         | varchar(1)  | YES  |     | NULL    |                |
| note         | text        | YES  |     | NULL    |                |
+--------------+-------------+------+-----+---------+----------------+
```

```javascript
describe unitmeasure;
+-------------+-------------+------+-----+---------+----------------+
| Field       | Type        | Null | Key | Default | Extra          |
+-------------+-------------+------+-----+---------+----------------+
| id          | int(11)     | NO   | PRI | NULL    | auto_increment |
| unitmeasure | text        | YES  |     | NULL    |                |
| label       | text        | YES  |     | NULL    |                |
| altLabel    | text        | YES  |     | NULL    |                |
| definition  | text        | YES  |     | NULL    |                |
| notation    | varchar(32) | YES  |     | NULL    |                |
+-------------+-------------+------+-----+---------+----------------+
```

### Sample Queries

```sql
select indicator_group, label from inno.indicator_groups;
```

```sql
select * from inno.indicators where membership LIKE 'http://semantic.digital-agenda-data.eu/codelist/indicator-group/mobile%';
```

```sql
select distinct t2.label AS breakdown_lbl, t3.label AS group_lbl from inno.observations t1, inno.breakdown t2, inno.breakdown_groups t3 where t1.indicator='e_pmd' AND t1.breakdown=t2.notation AND t2.membership LIKE CONCAT(t3.breakdown_group,'%');
```