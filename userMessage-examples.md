```js

const rejectSuggestion = {
  text: 'No',
  userId: 1,
  params: {
    location_id: '5745e1127f81d20300bcc25c'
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
  params: {
    activity_type: 'eat'
  },
  action: 'string:type'
}

const setActivityType = {
  text: 'Eat',
  userId: 1,
  params: {
    activity_type: 'eat'
  },
  action: 'string:type'
}

const setPartyType = {
  text: 'Date',
  userId: 1,
  param: {
    party_type: 'date'
  },
  action: 'string:party_type'
}

const getLocationSuggestions = {
  text: 'Whatever',
  userId: 1,
  params: { 
    activity_type: 'eat' // optional: will override current activity type if there is one
  },
  action: 'string:get_location_suggestions'
}

const findLocation = {
  text: 'Applebees',
  userId: 1,
  action: 'string:find_location'
}
```