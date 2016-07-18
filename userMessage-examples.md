```js

const rejectSuggestion = {
  text: 'No',
  userId: 1,
  responseOption: {
    paramName: 'location_id',
    paramValue: '5745e1127f81d20300bcc25c'
  },
  action: 'string:start'
}


const start = {
  text: 'I am bored',
  userId: 1,
  action: 'string:start'
}

const setActivityType = {
  text: 'Eat',
  userId: 1,
  responseOption: {
    paramName: 'activity_type',
    paramValue: 'eat'
  },
  action: 'string:type'
}

const setActivityType = {
  text: 'Eat',
  userId: 1,
  responseOption: {
    paramName: 'activity_type',
    paramValue: 'eat'
  },
  action: 'string:type'
}

const setPartyType = {
  text: 'Date',
  userId: 1,
  responseOption: {
    paramName: 'party_type',
    paramValue: 'date'
  },
  action: 'string:party_type'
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