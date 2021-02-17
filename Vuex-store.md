# Tender Vuex state management
What does our component need to work properly.

## State

### authInformation
Information about the logged user
- name
- bio (description)
- email

### animals
- photos []
- name
- description
- age
- adoptionType (permanent, temporal)
- specie 
- adoptionFlow? ('I give in adoption', 'he is searching for adoption') (toAdopt/toBeAdopted)

### messages ?

- allMessages: data from the custom component with all the messages
- newMessages
- newPetitions (to adopt my animals)

### filters
Search criteria of the animals we want to adopt (age, species, etc)

### petitions
REceived petition to adopt our animals
- user
- status (accepted, rejected)
- datatime

