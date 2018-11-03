In order of probable implementation.

Callback notation is documented [here](https://github.com/mpcjanssen/simpletask-android/blob/master/app/src/main/assets/script.en.md)

# onFilter -> boolean

This callback is called for every task in and hides the task (if return is `false`) or shows it for any other return value.

# onDisplay -> string (with formatting?)

Rewrites the task for displaying. This allows filtering of certain parts.

# onCalendarSync -> (start timestamp, end timestamp)

Returns the timespan for the calendar appointment or `nil` if no appointment should be created.

# onUpdate -> string

Is called when changing tasks, allows rewriting of the task (for example to sort tags or lists)

# onComplete -> task string ?

Maybe to replace the current recurrence implementation. Would be nice if this could call any random intent.

# onCreation -> string

Suggested in #349. Is called when creating a task, will provide the source of the task (UI, intent, etc) to provide options to add tags for background tasks. Can call `onUpdate` if needed.