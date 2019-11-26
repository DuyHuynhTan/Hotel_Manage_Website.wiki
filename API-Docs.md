## User
Using laravel Login. Return Json format.( username, email, status, ...)

## ROOM TYPE
**GET**: `/api/room-type` 
### array[]
- id: `integer`
- name: `string`
- image: `string`
- price: `integer`
- idCategory: `integer` (1: Single Room, 2: ... )
- description: `string`
- rating: `integer`


**GET**: `/api/room-type/{id}` 

**POST**: `/api/room-type`
- name: `string`
- idCategory: `string`

**PUT**: `/api/room-type/{id}`

**DELETE**: `/api/room/{id}`

## ROOM
**GET**: `/api/{id-room-type}/room` 
### array[]
- id: `string`
- name: `string`
- idCategory: `string` (1: Single Room, 2: ... )
- status: `string` (0: empty, 1: booked)

**GET**: `/api/{id-room-type}/room/{id}` 
- id: `integer`
- name: `string`
- idCategory: `integer` (1: Single Room, 2: ... )
- status: `integer` (0: empty, 1: booked)

**POST**: /api/{id-room-type}/room
- name: `string`
- idCategory: `integer`

**PUT**: `/api/{id-room-type}/room/{id}`

**DELETE**: `/api/{id-room-type}/room/{id}`

## FOOD CATEGORY
**GET**: `/api/food-category`
### array[]
- id: `integer`(1: Main, 2: ...)
- name: `string`

**GET**: `/api/food-category/{id}`

**POST**: `/api/food-category`

**PUT**: `/api/food-category/{id}`

**DELETE**: `/api/food-category/{id}`

## FOOD 
**GET**: `/api/food`
### array[]
- id: `integer`(1: Main, 2: ...)
- name: `string`
- description: `string`
- price: `integer`
- idCategory: `integer`

**GET**: `/api/food/{id}`

**POST**: `/api/food`

**PUT**: `/api/food/{id}`

**DELETE**: `/api/food/{id}`

## RESERVATION
**GET**: `/api/reservation`
### array[]
- id: `integer`
- idRoom: `integer`
- name: `string`
- phone: `string`
- email: `string`
- dateIn: `datetime`
- dateOut: `datetime`
- note: `string`

**GET**: `/api/reservation/{id}`

**POST**: `/api/reservation`

- phone: `string` or email: `string` (required)
- dateIn: `datetime` (required)
- dateOut: `datetime` (required)
- note: `string` (optional)
- name: `string` (optional)

**PUT**: `/api/reservation/{id}`

**DELETE**: `/api/reservation/{id}`

## BILL
**GET**: `/api/bill`
### array[]
- id: `integer`
- content: `integer`
- price: `integer`
- idReservation: `string`

**GET**: `/api/bill/{id}`

**POST**: `/api/bill`

**PUT**: `/api/bill/{id}`

**DELETE**: `/api/bill/{id}`

## NEWS
**GET**: `/api/news`
### array[]
- id: `integer`
- content: `string`
- image: `string`

## NOTE: if error when CRUD, return status + message (example: 403: Forbidden)