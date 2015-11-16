# Service description
Service allow body to set a comprtroller for body response times. Actually system is checking for problems with no response for certain period. Cobrand implements rules for problems in order to determine actions to be taken (this functionality has to be expanded).
It has been made under alerts
# New Features
The feature has to be expanded, actually systema allows to send mail to body controller when problem deadline is  
## Problem object
* Has new field lastupdate_council, this is set in sub update_problem in /perllib/FixMyStreet/App/Controller/Report/Update.pm
* Has new property deadline, that returns string set by cobrand or "noDeadLine": /perllib/FixMyStreet/DB/Result/Problem.pm
* Resulset has new task sub alert_deadlines in /perllib/FixMyStreet/DB/ResultSet/Problem.pm, wich is called from /bin/alert-deadlines in a cronjob.
## Cobrand Rules
Are set in the next way:
* sub problem_rules {
	return (
		'<problem_group(id)>' => [
			{
				'max_time' => (days),
				'action' => 'problem-overdue'
			},...
Where max_time is integer working days to check 