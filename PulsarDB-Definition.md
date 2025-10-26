<details>
  <summary><strong>Database Diagram</strong></summary>

  <p>
    <img src="https://github.com/user-attachments/assets/b5171f09-babf-4bfb-93dd-958d2abf032a" alt="DB diagram" width="900" />
  </p>
</details>


<details>
<summary><strong>Table: categories</strong> — Contains all available race categories and their default behaviour</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---|---|---|---|
| id | INTEGER | no | yes | no |  | Unique ID of the category |  |
| disp_order | INTEGER | yes | no | no |  | Order the category appears in lists/drop-downs |  |
| name | TEXT | no | no | no |  | Category name |  |
| finish | INTEGER | no | no | yes |  | Default Finish Line | references finish_lines(id) |
| run_timeout | INTEGER | yes | no | no |  | Value in seconds of when a run is completed if no finish line time is recorded |  |
| bump_et | TEXT | yes | no | no |  | Bump spot for heads up qualifying |  |
| tree | INTEGER | no | no | yes |  | Default starting light sequence | references tree_types(id) |
| elim_mode | INTEGER | no | no | no |  | Method of elimination | 0=No Breakout <br>1=Breakout <br>2=Breakout unless same class |
| split_tree | INTEGER | no | no | no |  | Allows different tree types in each lane | 0=Not Allowed <br>1=Allowed |
| stagger_tree | INTEGER | no | no | no |  | Staggered tree in qualifying/practice. Eliminations always have staggered trees | 0=Disabled <br>1=Enabled |
| start_mode | INTEGER | no | no | no |  | Method of starting runs | 0=Remote, console backup <br>1=Remote or console <br>2=Console only <br>3=Auto Start |
| stage_freeze | INTEGER | no | no | no |  | Stage Freeze function enable (rollback prevention) | 0=Disabled <br>1=Enabled |
| ds_foul | INTEGER | no | no | no |  | Deep Stage Foul enable | 0=Disabled <br>1=Enabled |
| sb_elim_speed | INTEGER | no | no | no |  | Show speeds on the scoreboards during eliminations | 0=Disabled <br>1=Enabled |
| sb_units | INTEGER | yes | no | no |  | Speed units to display on the scoreboards | 0=System default <br>1=Cycle between MPH and km/h |
| worst_foul | INTEGER | no | no | no |  | In eliminations, award the win to the least-worst foul instead of the second foul | 0=Disabled <br>1=Enabled |
| foul_empty | INTEGER | no | no | no |  | Display the red light in a lane if no vehicle has staged | 0=Disabled <br>1=Enabled |
| as_settle | INTEGER | yes | no | no |  | Auto Start Settle Time. Time in milliseconds after staging for the staging to be recognised as valid | |
| as_stagetostart | INTEGER | yes | no | no |  | Auto Start Stage to Start. Time in milliseconds after valid staging has been established when the start sequence begins |  |
| as_variance | INTEGER | yes | no | no |  | Auto Start Variance. Maximum random time in milliseconds to be added to the Stage to Start time |  |
| as_timeout | INTEGER | yes | no | no |  | Auto Start Timeout. Time in milliseconds after the first valid stage for the second competitor to fully stage |  |
| def_class | INTEGER | yes | no | yes |  | Default class designation to competitors without an assigned class | references classes(id) |
| last_mode | INTEGER | yes | no | no |  | Last run mode | 0=Practice <br>1=Qualifying <br>2=Eliminations <br>3=Q+E Combo (winner of each race placed on the qualifying list) |
| last_round | INTEGER | yes | no | no |  | Last round number |  |
| delay_min | INTEGER | yes | no | no |  | Minimum delay time in milliseconds for a Delay tree |  |
| delay_max | INTEGER | yes | no | no |  | Maximum delay time in milliseconds for a Delay tree |  |
| fixed_tree | INTEGER | no | no | no |  | Lock the tree type from being changed in the operator console | 0=Disabled <br>1=Enabled |
| fixed_track | INTEGER | no | no | no |  | Lock the track length from being changed in the operator console | 0=Disabled <br>1=Enabled |
| sb_timeout | INTEGER | no | no | no |  | Time in seconds after the run completes before clearing the scoreboards | Null or 0=No timeout |

**Notes / Business rules**
- UNIQUE(name)
- PRIMARY KEY(id)

**CREATE statement**
```sql
CREATE TABLE "categories" (
	"id"	INTEGER NOT NULL,
	"disp_order"	INTEGER,
	"name"	TEXT NOT NULL,
	"finish"	INTEGER NOT NULL,
	"run_timeout"	INTEGER,
	"bump_et"	TEXT,
	"tree"	INTEGER NOT NULL,
	"elim_mode"	INTEGER NOT NULL,
	"split_tree"	INTEGER NOT NULL,
	"stagger_tree"	INTEGER NOT NULL,
	"start_mode"	INTEGER NOT NULL,
	"stage_freeze"	INTEGER NOT NULL,
	"ds_foul"	INTEGER NOT NULL,
	"sb_elim_speed"	INTEGER NOT NULL,
	"sb_units"	INTEGER,
	"worst_foul"	INTEGER NOT NULL,
	"foul_empty"	INTEGER NOT NULL,
	"as_settle"	INTEGER,
	"as_stagetostart"	INTEGER,
	"as_variance"	INTEGER,
	"as_timeout"	INTEGER,
	"def_class"	INTEGER,
	"last_mode"	INTEGER,
	"last_round"	INTEGER,
	PRIMARY KEY("id"),
	UNIQUE("name"),
	FOREIGN KEY("def_class") REFERENCES "classes"("id"),
	FOREIGN KEY("finish") REFERENCES "finish_lines"("id"),
	FOREIGN KEY("tree") REFERENCES "tree_types"("id")
)
```

</details>

<details>
<summary><strong>Table: class_indexes</strong> — Contains all default class indexes</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---|---|---|---|
| category_id | INTEGER | no | no | yes |  | Parent category ID number | references categories(id) |
| class_id | INTEGER | no | yes* | yes |  | Parent class ID number | part of composite PK; references classes(id) |
| finish | INTEGER | no | yes* | yes |  | Finish line ID that the index relates to | part of composite PK; references finish_lines(id) |
| min_index | TEXT | yes | no | no |  | Minimum allowable index/dial-in | Text written as numeric (00.00) |
| max_index | TEXT | yes | no | no |  | Maximum allowable index/dial-in | Text written as numeric (00.00) |

**Notes / Business rules**
- PRIMARY KEY(class_id, finish, category_id)

**CREATE statement**
```sql
CREATE TABLE "class_indexes" (
	"category_id"	INTEGER NOT NULL,
	"class_id"	INTEGER NOT NULL,
	"finish"	INTEGER NOT NULL,
	"min_index"	TEXT,
	"max_index"	TEXT,
	PRIMARY KEY("class_id","finish","category_id"),
	FOREIGN KEY("category_id") REFERENCES "categories"("id"),
	FOREIGN KEY("class_id") REFERENCES "classes"("id"),
	FOREIGN KEY("finish") REFERENCES "finish_lines"("id")
)
```

</details>

<details>
<summary><strong>Table: classes</strong> — List of all classes by category</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Class ID number |  |
| category | INTEGER | no | no | yes |  | Parent category | references categories(id) |
| name | TEXT | no | no | no |  | Class prefix |  |

**CREATE statement**
```sql
CREATE TABLE "classes" (
	`id`	INTEGER NOT NULL,
	`category`	INTEGER NOT NULL,
	`name`	TEXT NOT NULL,
	PRIMARY KEY(`id`),
	FOREIGN KEY(`category`) REFERENCES `categories`(`id`)
)
```

</details>

<details>
<summary><strong>Table: devices</strong> — Lists all timekeeping devices in the system</summary>

**Metadata**
- Owner:
- Sensitivity:
- Source:
- Last updated: 2025-10-18

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Unique device ID number |  |
| manufacturer | TEXT | yes | no | no |  | Device manufacturer |  |
| model | TEXT | yes | no | no |  | Device model name |  |
| serialnum | TEXT | yes | no | no |  | Device serial number |  |
| ip4address | TEXT | yes | no | no |  | Device IPv4 address | Text as IP address (x.x.x.x) |
| macaddress | TEXT | yes | no | no |  | Device MAC address | Text as MAC address |
| io_ports | INTEGER | no | no | no |  | Number of physical input/output ports |  |
| input_ports | INTEGER | no | no | no |  | Number of dedicated timing inputs |  |
| output_ports | INTEGER | no | no | no |  | Number of output only ports |  |
| cert_expiry | TEXT | yes | no | no |  | Test certificate expiry date | Text as date (YYYY-MM-DD) |

**CREATE statement**
```sql
CREATE TABLE `devices` (
	`id`	INTEGER NOT NULL,
	`manufacturer`	TEXT,
	`model`	TEXT,
	`serialnum`	TEXT,
	`ip4address`	TEXT,
	`macaddress`	TEXT,
	`connected`	INTEGER NOT NULL,
	`io_ports`	INTEGER NOT NULL,
	`input_ports`	INTEGER NOT NULL,
	`output_ports`	INTEGER NOT NULL,
	`cert_expiry`	TEXT,
	PRIMARY KEY(`id`)
)
```

</details>

<details>
<summary><strong>Table: event_log</strong> — Stores raw timestamps from the timekeeping devices</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Unique event ID |  |
| timestamp | TEXT | no | no | no |  | Recorded timestamp in UTC | Text as datetime (YYYY-MM-DDTHH:MM:SS.nnnnnnnnnZ)  |
| state | INTEGER | no | no | no |  | Rising or falling state change | 0=Falling <br>1=Rising |
| io_id | INTEGER | no | no | yes |  | Individual IO ID number | references io(id) |

**CREATE statement**
```sql
CREATE TABLE "event_log" (
	`id`	INTEGER NOT NULL,
	`timestamp`	TEXT NOT NULL,
	`state`	INTEGER NOT NULL,
	`io_id`	INTEGER NOT NULL,
	PRIMARY KEY(`id`),
	FOREIGN KEY(`io_id`) REFERENCES `io`(`id`)
)
```

</details>

<details>
<summary><strong>Table: finish_lines</strong> — Lists allowable finish lines and the associated timing point</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Unique finish line ID |  |
| timing_point | INTEGER | no | no | yes |  | Associated timing point | references timing_points(id) |
| description | TEXT | yes | no | no |  | Friendly name (e.g. 1/4 Mile or 402.336m) |  |

**CREATE statement**
```sql
CREATE TABLE "finish_lines" (
	"id"	INTEGER NOT NULL,
	"timing_point"	INTEGER NOT NULL,
	"description"	TEXT,
	PRIMARY KEY("id"),
	FOREIGN KEY("timing_point") REFERENCES "timing_points"("id")
)
```

</details>

<details>
<summary><strong>Table: io</strong> — List of all physical and virtual system inputs and outputs</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Unique IO ID |  |
| device_id | INTEGER | no | no | yes |  | Parent device | references devices(id) |
| direction | INTEGER | no | no | no |  | Rising/Falling (Active High/Low) | 0=Falling <br>1=Rising |
| virtual | INTEGER | no | no | no |  | Enabled if the IO is virtual | 0=Disabled <br>1=Enabled |
| timing_point | INTEGER | yes | no | yes |  | Associated timing point | references timing_points(id) |
| lane | INTEGER | yes | no | no |  | ID of the associated lane | 0=Left <br>1=Right |

**CREATE statement**
```sql
CREATE TABLE "io" (
	`id`	INTEGER NOT NULL,
	`device_id`	INTEGER NOT NULL,
	`direction`	INTEGER NOT NULL,
	`virtual`	INTEGER NOT NULL,
	`timing_point`	INTEGER,
	`lane`	INTEGER,
	FOREIGN KEY(`device_id`) REFERENCES `devices`(`id`),
	PRIMARY KEY(`id`),
	FOREIGN KEY(`timing_point`) REFERENCES `timing_points`(`id`)
)
```

</details>

<details>
<summary><strong>Table: pairings</strong> — Lists pre-determined pairings for qualifying and eliminations</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Unique pairing ID |  |
| category | INTEGER | no | no | yes |  | Parent category ID number | references categories(id) |
| order | INTEGER | no | no | no |  | Expected place in the order of pairs (e.g. last pair in qualifying) |  |
| mode | INTEGER | no | no | no |  | Run mode | 1=Qualifying <br>2=Eliminations <br>3=Q+E Combo (winner of each race placed on the qualifying list) <br>_Note: Practice is technically possible but will not be implemented at this stage_ |
| round | INTEGER | no | no | no |  | Round number |  |

**CREATE statement**
```sql
CREATE TABLE "pairings" (
	`id`	INTEGER NOT NULL,
	`category`	INTEGER NOT NULL,
	`order`	INTEGER NOT NULL,
	`mode`	INTEGER NOT NULL,
	`round`	INTEGER NOT NULL,
	PRIMARY KEY(`id`),
	FOREIGN KEY(`category`) REFERENCES `categories`(`id`)
)
```

</details>

<details>
<summary><strong>Table: pairings_racers</strong> — Individual pairings competitors</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Unique pairing racer ID |  |
| pairing | INTEGER | no | no | yes |  | Pairing ID | references pairings(id) |
| lane | INTEGER | yes | no | no |  | Lane number | 0=Left <br>1=Right |
| racer_id | TEXT | no | no | no |  | Racer ID number | references racers(id) |

**CREATE statement**
```sql
CREATE TABLE "pairings_racers" (
	"id"	INTEGER NOT NULL,
	"pairing"	INTEGER NOT NULL,
	"lane"	INTEGER,
	"racer_id"	INTEGER NOT NULL,
	PRIMARY KEY("id"),
	FOREIGN KEY("pairing") REFERENCES "racers"("id"),
	FOREIGN KEY("racer_id") REFERENCES ""
)
```

</details>

<details>
<summary><strong>Table: pairs</strong> — Contains all the race details for the current event</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Unique Pair ID |  |
| round | INTEGER | no | no | yes |  | Round ID | references rounds(id) |
| start_event | INTEGER | no | no | yes |  | Sequence start event ID | references event_log(id) |
| guard_en | INTEGER | no | no | no |  | Shows if the guard beam was enabled for that run | 0=Disabled <br>1=Enabled |
| finish | INTEGER | no | no | yes |  | Finish line ID | references finish_lines(id) |
| start_mode | INTEGER | no | no | no |  | Start mode | 0=Remote, console backup <br>1=Remote or console <br>2=Console only <br>3=Auto Start |
| stage_freeze | INTEGER | no | no | no |  | Stage Freeze function enable (rollback prevention) | 0=Disabled <br>1=Enabled |
| ds_foul | INTEGER | no | no | no |  | Deep Stage Foul enable | 0=Disabled <br>1=Enabled |
| worst_foul | INTEGER | no | no | no |  | In eliminations, award the win to the least-worst foul instead of the second foul | 0=Disabled <br>1=Enabled |
| tree_delay | INTEGER | yes | no | no |  | The random start sequence delay in milliseconds if a Delay type tree was used |  |
as_settle | INTEGER | yes | no | no |  | Auto Start Settle Time. Time in milliseconds after staging for the staging to be recognised as valid | |
| as_stagetostart | INTEGER | yes | no | no |  | Auto Start Stage to Start. Time in milliseconds after valid staging has been established when the start sequence begins |  |
| as_variance | INTEGER | yes | no | no |  | Auto Start Variance. Maximum random time in milliseconds to be added to the Stage to Start time |  |
| as_timeout | INTEGER | yes | no | no |  | Auto Start Timeout. Time in milliseconds after the first valid stage for the second competitor to fully stage | Whole seconds |

**CREATE statement**
```sql
CREATE TABLE "pairs" (
	"id"	INTEGER NOT NULL,
	"round"	INTEGER NOT NULL,
	"start_event"	INTEGER NOT NULL,
	"guard_en"	INTEGER NOT NULL,
	"finish"	INTEGER NOT NULL,
	"start_mode"	INTEGER NOT NULL,
	"stage_freeze"	INTEGER NOT NULL,
	"ds_foul"	INTEGER NOT NULL,
	"worst_foul"	INTEGER NOT NULL,
	"tree_delay"	INTEGER,
	"as_settle"	INTEGER,
	"as_stagetostart"	INTEGER,
	"as_variance"	INTEGER,
	"as_timeout"	INTEGER,
	PRIMARY KEY("id"),
	FOREIGN KEY("finish") REFERENCES "finish_lines"("id"),
	FOREIGN KEY("round") REFERENCES "rounds"("id"),
	FOREIGN KEY("start_event") REFERENCES "event_log"("id")
)
```

</details>

<details>
<summary><strong>Table: racers</strong> — Contains all racers for the current event</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Unique racer ID |  |
| category | INTEGER | no | no | yes |  | Parent category | references categories(id) |
| race_number | TEXT | no | no | no |  | Vehicle race number |  |
| class | INTEGER | yes | no | yes |  | Vehicle class | references classes(id) |
| name | TEXT | yes | no | no |  | Racer's name |  |
| model | TEXT | yes | no | no |  | Vehicle model |  |
| personal_index | TEXT | yes | no | no |  | Personal index for CIC purposes | Text as numeric (00.00) |
| event_index | TEXT | yes | no | no |  | Event index for CIC purposes | Text as numeric (00.00) |
| pref_tree | INTEGER | yes | no | yes |  | Preferred start sequence type | references tree_types(id) |

**CREATE statement**
```sql
CREATE TABLE "racers" (
	"id"	INTEGER NOT NULL,
	"category"	INTEGER NOT NULL,
	"race_number"	TEXT NOT NULL,
	"class"	INTEGER,
	"name"	TEXT,
	"model"	TEXT,
	"personal_index"	TEXT,
	"event_index"	TEXT,
	"pref_tree"	INTEGER,
	PRIMARY KEY("id"),
	FOREIGN KEY("category") REFERENCES "categories"("id"),
	FOREIGN KEY("class") REFERENCES "classes"("id"),
	FOREIGN KEY("pref_tree") REFERENCES "tree_types"("id")
)
```

</details>

<details>
<summary><strong>Table: rounds</strong> — Lists all of the rounds containing runs</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Unique round ID |  |
| category | INTEGER | no | no | yes |  | Parent category ID | references categories(id) |
| mode | INTEGER | no | no | no |  | Run mode | 0=Practice <br>1=Qualifying <br>2=Eliminations <br>3=Q+E Combo (winner of each race placed on the qualifying list) |
| number | INTEGER | yes | no | no |  | Round number |  |

**CREATE statement**
```sql
CREATE TABLE `rounds` (
	`id`	INTEGER NOT NULL,
	`category`	INTEGER NOT NULL,
	`mode`	INTEGER NOT NULL,
	`number`	INTEGER,
	FOREIGN KEY(`category`) REFERENCES `categories`(`id`),
	PRIMARY KEY(`id`)
)
```

</details>

<details>
<summary><strong>Table: run_events</strong> — Associates system events with individual runs</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Unique run event ID |  |
| run | INTEGER | no | no | yes |  | Parent run ID | references runs(id) |
| event | INTEGER | no | no | yes |  | Associated system event | references event_log(id) |

**CREATE statement**
```sql
CREATE TABLE `run_events` (
	`id`	INTEGER NOT NULL,
	`run`	INTEGER NOT NULL,
	`event`	INTEGER NOT NULL,
	FOREIGN KEY(`run`) REFERENCES `runs`(`id`),
	FOREIGN KEY(`event`) REFERENCES `event_log`(`id`),
	PRIMARY KEY(`id`)
)
```

</details>

<details>
<summary><strong>Table: runs</strong> — Individual lane runs</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Unique run ID |  |
| pair | INTEGER | no | no | yes |  | Parent pair ID | references pairs(id) |
| lane | INTEGER | no | no | no |  | Lane number | 0=Left <br>1=Right |
| racer_id | TEXT | no | no | no |  | Racer ID number | references racers(id) |
| handicap_index | TEXT | yes | no | no |  | Individual un index/dial-in | Text as numeric (00.00) |
| tree | INTEGER | no | no | yes |  | Individual tree sequence | references tree_types(id) |

**CREATE statement**
```sql
CREATE TABLE "runs" (
	"id"	INTEGER NOT NULL,
	"pair"	INTEGER NOT NULL,
	"lane"	INTEGER NOT NULL,
	"racer_id"	INTEGER,
	"handicap_index"	TEXT,
	"tree"	INTEGER NOT NULL,
	PRIMARY KEY("id"),
	FOREIGN KEY("pair") REFERENCES "pairs"("id"),
	FOREIGN KEY("racer_id") REFERENCES "",
	FOREIGN KEY("tree") REFERENCES "tree_types"("id")
)
```

</details>

<details>
<summary><strong>Table: speed_traps</strong> — Defines the system's speed traps, referenced to two timing points</summary>

**Metadata**
- Owner:
- Sensitivity:
- Source:
- Last updated: 2025-10-18

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Unique speed trap ID |  |
| start_input | INTEGER | no | no | yes |  | Timing point ID of the start of the speed trap | references timing_points(id) |
| stop_input | INTEGER | no | no | yes |  | Timing point ID of the start of the speed trap | references timing_points(id) |
| name | TEXT | no | no | no |  | Speed trap friendly name (e.g. 330' Speed, 100.584m km/h) |  |

**CREATE statement**
```sql
CREATE TABLE "speed_traps" (
	`id`	INTEGER NOT NULL,
	`start_input`	INTEGER NOT NULL,
	`stop_input`	INTEGER NOT NULL,
	`name`	TEXT NOT NULL,
	FOREIGN KEY(`start_input`) REFERENCES `timing_points`(`id`),
	PRIMARY KEY(`id`),
	FOREIGN KEY(`stop_input`) REFERENCES `timing_points`(`id`)
)
```

</details>

<details>
<summary><strong>Table: timing_points</strong> — Defines timing points (for both lanes)</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Unique timing point ID |  |
| distance | TEXT | no | no | no |  | Distance of the timing point in metres, measured from the course start | Text as numeric (000.000) |
| function | INTEGER | no | no | no |  | Specialist function of the timing point | 0=Incremental (general timing) <br>1=Start signal <br>2=Pre-Stage <br>3=Stage <br>4=Stage Freeze <br>5=Guard |
| name | TEXT | no | no | no |  | Timing point friendly name (e.g. 18m, 594') |  |

**CREATE statement**
```sql
CREATE TABLE "timing_points" (
	"id"	INTEGER NOT NULL,
	"distance"	TEXT NOT NULL,
	"function"	INTEGER NOT NULL,
	"name"	TEXT NOT NULL,
	PRIMARY KEY("id")
)
```

</details>

<details>
<summary><strong>Table: tree_types</strong> — Defines startling light sequences</summary>

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  | Unique tree type ID |  |
| name | TEXT | no | no | no |  | Tree type friendly name (e.g. .4 Pro) |  |
| countdown_speed | INTEGER | no | no | no |  | Time in milliseconds between each phase of the sequence | Text as numeric (0.0) |
| countdown_type | INTEGER | no | no | no |  | Sequence type | 0=All ambers, green <br>1=Individual ambers, green <br>2=Delay (Individual ambers, first ambers delayed between 0.05 and 0.15 seconds) <br>3=Cross-over (Individual ambers, first amber to illuminate appears on both sides of the tree <br>Instant green |

**CREATE statement**
```sql
CREATE TABLE `tree_types` (
	`id`	INTEGER NOT NULL,
	`name`	TEXT NOT NULL,
	`countdown_speed`	INTEGER NOT NULL,
	`countdown_type`	INTEGER NOT NULL,
	PRIMARY KEY(`id`)
)
```

</details>