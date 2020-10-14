based on [CP Run Entity](https://github.com/EpamLifeSciencesTeam/cmwl_pipeline/wiki/CP-Run-Entity): 

id + project + project version + params + status + time_start + time_end + user + results

|   | parameter       | description                                                                                |
|---|-----------------|--------------------------------------------------------------------------------------------|
| 1 | run_id          | PK                                                                                         |
| 2 | project_id      | FK                                                                                         |
| 3 | project version | another FK? (this is sorta 'Project' field but it's not presented in the [CP Project Table](https://github.com/EpamLifeSciencesTeam/cmwl_pipeline/wiki/CP-Project-Table)) |
| 4 | status          |                                                                                            |
| 5 | time_start      |                                                                                            |
| 6 | time_end        |                                                                                            |
| 7 | user_id         | FK                                                                                             |
| 8 | results         |                                                                                            |
| 9 | cmwl_workflow_id|                                                                                            |
