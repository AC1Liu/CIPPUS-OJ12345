English | [中文](README.zh.md)

# CIPPUS Online Judge System

An online judge system based on [SYZOJ](https://github.com/syzoj/syzoj), useful for ACM/ICPC contests and practices.

### Enhanced features

- To prevent abuse of the platform, only activated accounts can have access to the system.

- Added a real-name and student ID number verification process, where only administrators can view the provided information and decide whether to activate the registered account.

- Only people who manage the problem can access its test data.

- A new Distributed Files section has been added to the competition, facilitating easy upload and download of competition files and solutions.

- A "one-click export of competition results" function has been added, eliminating the hassle of result compilation (only available to competition administrators).

- Implemented rank freezing and roll-ranking functionality for ICPC-format contests, which fully replicates real competition conditions.

### Note

After registering the first admin account on the platform, first you need to open the database program.

```bash
mysql
```

Then execute the following SQL command to activate it:

```sql
UPDATE `syzoj`.`user` SET `pending` = 1 WHERE `id` = 1;
```

Please report any bugs in the issue if you find them.

#### V 1.3

**New Features**

- A built-in roll-ranking function is added for ICPC-format contests, supporting manual freezing and unfreezing of the contest ranking.

- The compilation status after submission is hidden for OI-format contests, making it more consistent with the style of actual contests.

- Optimized the visual experience and removed some redundant visual content.

**Bug Fixes**

- Fixed the issue that the leaderboard might be empty in some OI-format contests.

- Fixed the variable type problem of the student ID field.

#### V 1.2

Initial Release.