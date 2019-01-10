# RTS2 Databases

## Getting to Databases from PSQL

In a shell on bigpop type 
`psql stars`
This will open a psql command line interface. For a list of psql commands type \help. To list all the available tables use the \dt command. You can also enter sql commands directly simply like:
`select * from observations  order by obs_id desc limit 100`

## Tables
In the description below the '*` is the primary key

### Observations:

 tar_id | *obs_id |      obs_ra       |      obs_dec      |     obs_alt      |      obs_az      |           obs_slew            |           obs_start           | obs_state |            obs_end            | plan_id | user_input

### images 

obs_id | img_id | obs_subtype |        img_date        | img_usec | img_exposure | img_temperature |     img_alt      |      img_az      | med_id | camera_name | mount_name | delete_flag | process_bitfield | img_err_ra | img_err_dec | img_err | img_limmag | img_qmagmax |                                 img_path                                 | filter_id | img_fwhm

### targets

 tar_id | type_id |  tar_name   | tar_ra | tar_dec |      tar_comment      | tar_enabled | tar_priority | tar_bonus | tar_bonus_time | tar_next_observable | tar_info | interruptible | tar_pm_ra | tar_pm_dec | tar_telescope_mode

