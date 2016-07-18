```js
const rejectSuggestion = {
  text: 'No',
  userId: 1,
  responseOption: {
    paramName: 'location_id',
    paramValue: '5745e1127f81d20300bcc25c'
  },
  action: 'string:reject_location_suggestion'
}

const acceptSuggestion = {
  text: 'Yes',
  userId: 1,
  responseOption: {
    paramName: 'location_id',
    paramValue: '5745e1127f81d20300bcc25c'
  },
  action: 'string:accept_location_suggestion'
}

const getLocationSuggestions = {
  text: 'Whatever',
  userId: 1,
  responseOption: { // optional: will override current activity type if there is one
    paramName: 'activity_type',
    paramValue: 'eat'
  },
  action: 'string:get_location_suggestions'
}

const findLocation = {
  text: 'Applebees',
  userId: 1,
  action: 'string:find_location'
}
```