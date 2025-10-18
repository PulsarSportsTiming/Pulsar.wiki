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
| as_settle | TEXT | yes | no | no |  | Auto Start Settle Time. Time in seconds after staging for the staging to be recognised as valid | Text written as numeric (0.0) |
| as_stagetostart | TEXT | yes | no | no |  | Auto Start Stage to Start. Time in seconds after valid staging has been established when the start sequence begins | Text written as numeric (0.0) |
| as_variance | TEXT | yes | no | no |  | Auto Start Variance. Maximum random time in seconds to be added to the Stage to Start time | Text written as numeric (0.00) |
| as_timeout | INTEGER | yes | no | no |  | Auto Start Timeout. Time in seconds after the first valid stage for the second competitor to fully stage | Whole seconds |
| def_class | INTEGER | yes | no | yes |  | Default class designation to competitors without an assigned class | references classes(id) |
| last_mode | INTEGER | yes | no | no |  | Last run mode | 0=Practice <br>1=Qualifying <br>2=Eliminations <br>3=Q+E Combo (winner of each race placed on the qualifying list) |
| last_round | INTEGER | yes | no | no |  | Last round number |  |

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
	"as_settle"	TEXT,
	"as_stagetostart"	TEXT,
	"as_variance"	TEXT,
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
as_settle | TEXT | yes | no | no |  | Auto Start Settle Time. Time in seconds after staging for the staging to be recognised as valid | Text written as numeric (0.0) |
| as_stagetostart | TEXT | yes | no | no |  | Auto Start Stage to Start. Time in seconds after valid staging has been established when the start sequence begins | Text written as numeric (0.0) |
| as_variance | TEXT | yes | no | no |  | Auto Start Variance. Maximum random time in seconds to be added to the Stage to Start time | Text written as numeric (0.00) |
| as_timeout | INTEGER | yes | no | no |  | Auto Start Timeout. Time in seconds after the first valid stage for the second competitor to fully stage | Whole seconds |

**CREATE statement**
```sql
CREATE TABLE "pairs" (
	`id`	INTEGER NOT NULL,
	`round`	INTEGER NOT NULL,
	`start_event`	INTEGER NOT NULL,
	`guard_en`	INTEGER NOT NULL,
	`finish`	INTEGER NOT NULL,
	`start_mode`	INTEGER NOT NULL,
	`stage_freeze`	INTEGER NOT NULL,
	`ds_foul`	INTEGER NOT NULL,
	`worst_foul`	INTEGER NOT NULL,
	`as_settle`	TEXT,
	`as_timeout`	INTEGER,
	FOREIGN KEY(`start_event`) REFERENCES `event_log`(`id`),
	PRIMARY KEY(`id`),
	FOREIGN KEY(`finish`) REFERENCES `finish_lines`(`id`),
	FOREIGN KEY(`round`) REFERENCES `rounds`(`id`)
)
```

</details>

<details>
<summary><strong>Table: racers</strong> — (add a short one-line description)</summary>

**Metadata**
- Owner:
- Sensitivity:
- Source:
- Last updated: 2025-10-18

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  |  |  |
| category | INTEGER | no | no | yes |  |  | references categories(id) |
| race_number | TEXT | no | no | no |  |  |  |
| class | INTEGER | yes | no | yes |  |  | references classes(id) |
| name | TEXT | yes | no | no |  |  |  |
| model | TEXT | yes | no | no |  |  |  |
| personal_index | TEXT | yes | no | no |  |  |  |
| event_index | INTEGER | yes | no | no |  |  |  |
| pref_tree | INTEGER | yes | no | yes |  |  | references tree_types(id) |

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
	"event_index"	INTEGER,
	"pref_tree"	INTEGER,
	PRIMARY KEY("id"),
	FOREIGN KEY("category") REFERENCES "categories"("id"),
	FOREIGN KEY("class") REFERENCES "classes"("id"),
	FOREIGN KEY("pref_tree") REFERENCES "tree_types"("id")
)
```

</details>

<details>
<summary><strong>Table: rounds</strong> — (add a short one-line description)</summary>

**Metadata**
- Owner:
- Sensitivity:
- Source:
- Last updated: 2025-10-18

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  |  |  |
| category | INTEGER | no | no | yes |  |  | references categories(id) |
| mode | INTEGER | no | no | no |  |  |  |
| number | INTEGER | yes | no | no |  |  |  |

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
<summary><strong>Table: run_events</strong> — (add a short one-line description)</summary>

**Metadata**
- Owner:
- Sensitivity:
- Source:
- Last updated: 2025-10-18

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  |  |  |
| run | INTEGER | no | no | yes |  |  | references runs(id) |
| timing_point | INTEGER | no | no | yes |  |  | references timing_points(id) |
| event | INTEGER | no | no | yes |  |  | references event_log(id) |

**CREATE statement**
```sql
CREATE TABLE `run_events` (
	`id`	INTEGER NOT NULL,
	`run`	INTEGER NOT NULL,
	`timing_point`	INTEGER NOT NULL,
	`event`	INTEGER NOT NULL,
	FOREIGN KEY(`run`) REFERENCES `runs`(`id`),
	FOREIGN KEY(`timing_point`) REFERENCES `timing_points`(`id`),
	FOREIGN KEY(`event`) REFERENCES `event_log`(`id`),
	PRIMARY KEY(`id`)
)
```

</details>

<details>
<summary><strong>Table: run_queue</strong> — (add a short one-line description)</summary>

**Metadata**
- Owner:
- Sensitivity:
- Source:
- Last updated: 2025-10-18

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| queue_index | INTEGER | no | yes | no |  |  |  |
| category | INTEGER | no | no | yes |  |  | references categories(id) |
| mode | INTEGER | no | no | no |  |  |  |
| round | INTEGER | yes | no | no |  |  |  |
| finish | INTEGER | no | no | yes |  |  | references finish_lines(id) |

**CREATE statement**
```sql
CREATE TABLE "run_queue" (
	"queue_index"	INTEGER NOT NULL,
	"category"	INTEGER NOT NULL,
	"mode"	INTEGER NOT NULL,
	"round"	INTEGER,
	"finish"	INTEGER NOT NULL,
	PRIMARY KEY("queue_index"),
	FOREIGN KEY("category") REFERENCES "categories"("id"),
	FOREIGN KEY("finish") REFERENCES "finish_lines"("id")
)
```

</details>

<details>
<summary><strong>Table: run_queue_racers</strong> — (add a short one-line description)</summary>

**Metadata**
- Owner:
- Sensitivity:
- Source:
- Last updated: 2025-10-18

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| queue_index | INTEGER | no | yes* | no |  |  | part of composite PK |
| lane | INTEGER | no | yes* | no |  |  | part of composite PK |
| race_number | TEXT | yes | no | no |  |  |  |
| handicap_index | TEXT | yes | no | no |  |  |  |
| tree | INTEGER | no | no | no |  |  |  |

**Notes / Business rules**
- PRIMARY KEY(queue_index, lane)

**CREATE statement**
```sql
CREATE TABLE "run_queue_racers" (
	"queue_index"	INTEGER NOT NULL,
	"lane"	INTEGER NOT NULL,
	"race_number"	TEXT,
	"handicap_index"	TEXT,
	"tree"	INTEGER NOT NULL,
	PRIMARY KEY("queue_index","lane")
)
```

</details>

<details>
<summary><strong>Table: runs</strong> — (add a short one-line description)</summary>

**Metadata**
- Owner:
- Sensitivity:
- Source:
- Last updated: 2025-10-18

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  |  |  |
| pair | INTEGER | no | no | yes |  |  | references pairs(id) |
| lane | INTEGER | no | no | no |  |  |  |
| race_number | INTEGER | yes | no | no |  |  |  |
| handicap_index | INTEGER | yes | no | no |  |  |  |
| tree | INTEGER | no | no | yes |  |  | references tree_types(id) |

**CREATE statement**
```sql
CREATE TABLE `runs` (
	`id`	INTEGER NOT NULL,
	`pair`	INTEGER NOT NULL,
	`lane`	INTEGER NOT NULL,
	`race_number`	INTEGER,
	`handicap_index`	INTEGER,
	`tree`	INTEGER NOT NULL,
	FOREIGN KEY(`pair`) REFERENCES `pairs`(`id`),
	FOREIGN KEY(`tree`) REFERENCES `tree_types`(`id`),
	PRIMARY KEY(`id`)
)
```

</details>

<details>
<summary><strong>Table: speed_traps</strong> — (add a short one-line description)</summary>

**Metadata**
- Owner:
- Sensitivity:
- Source:
- Last updated: 2025-10-18

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  |  |  |
| start_input | INTEGER | no | no | yes |  |  | references timing_points(id) |
| stop_input | INTEGER | no | no | yes |  |  | references timing_points(id) |
| length | TEXT | no | no | no |  |  |  |

**CREATE statement**
```sql
CREATE TABLE "speed_traps" (
	`id`	INTEGER NOT NULL,
	`start_input`	INTEGER NOT NULL,
	`stop_input`	INTEGER NOT NULL,
	`length`	TEXT NOT NULL,
	FOREIGN KEY(`start_input`) REFERENCES `timing_points`(`id`),
	PRIMARY KEY(`id`),
	FOREIGN KEY(`stop_input`) REFERENCES `timing_points`(`id`)
)
```

</details>

<details>
<summary><strong>Table: timing_points</strong> — (add a short one-line description)</summary>

**Metadata**
- Owner:
- Sensitivity:
- Source:
- Last updated: 2025-10-18

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  |  |  |
| distance | TEXT | no | no | no |  |  |  |
| function | INTEGER | no | no | no |  |  |  |
| description | TEXT | no | no | no |  |  |  |

**CREATE statement**
```sql
CREATE TABLE "timing_points" (
	"id"	INTEGER NOT NULL,
	"distance"	TEXT NOT NULL,
	"function"	INTEGER NOT NULL,
	"description"	TEXT NOT NULL,
	PRIMARY KEY("id")
)
```

</details>

<details>
<summary><strong>Table: tree_types</strong> — (add a short one-line description)</summary>

**Metadata**
- Owner:
- Sensitivity:
- Source:
- Last updated: 2025-10-18

**Columns**

| Column | Type | Nullable | PK | FK | Default | Description | Values |
|---|---|:---:|:---:|:---:|---|---|---|
| id | INTEGER | no | yes | no |  |  |  |
| name | TEXT | no | no | no |  |  |  |
| countdown_speed | TEXT | no | no | no |  |  |  |
| countdown_type | TEXT | no | no | no |  |  |  |

**CREATE statement**
```sql
CREATE TABLE `tree_types` (
	`id`	INTEGER NOT NULL,
	`name`	TEXT NOT NULL,
	`countdown_speed`	TEXT NOT NULL,
	`countdown_type`	TEXT NOT NULL,
	PRIMARY KEY(`id`)
)
```

</details>