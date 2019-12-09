## Users

<table>
  <tr>
    <th>Column Name</th>
    <th>Data Type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>null false, primary key</td>
  </tr>
  <tr>
    <td>email</td>
    <td>string</td>
    <td>null false, indexed, unique</td>
  </tr>
  <tr>
    <td>firstname</td>
    <td>string</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>lastname</td>
    <td>string</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>password_digest</td>
    <td>string</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>session_token</td>
    <td>string</td>
    <td>null false, indexed, unique</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>null false</td>
  </tr>
</table>

* index on `email, unique: true`
* index on `session_token, unique: true`


## Events

<table>
  <tr>
    <th>Column Name</th>
    <th>Data Type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>null false, primary key</td>
  </tr>
  <tr>
    <td>name</td>
    <td>string</td>
    <td>null false, indexed</td>
  </tr>
  <tr>
    <td>info</td>
    <td>string</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>lat</td>
    <td>float</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>lng</td>
    <td>float</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>event_city</td>
    <td>string</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>event_state</td>
    <td>string</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>event_zipcode</td>
    <td>string</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>event_country</td>
    <td>string</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>type</td>
    <td>string</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>participation_open_time</td>
    <td>Time</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>participation_close_time</td>
    <td>Time</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>event_duration</td>
    <td>integer</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>phone</td>
    <td>string</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>skill_level</td>
    <td>string</td>
    <td>null false, indexed, unique</td>
  </tr>
  <tr>
    <td>rating</td>
    <td>rating</td>
    <td>null false, default 0</td>
  </tr>
  <tr>
    <td>address</td>
    <td>string</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>capacity</td>
    <td>integer</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>cost</td>
    <td>float</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>null false</td>
  </tr>
</table>

* index on `skill_level`
* index on `location`

## Reservations
<table>
  <tr>
    <th>Column Name</th>
    <th>Data Type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>null false, primary key</td>
  </tr>
  <tr>
    <td>time</td>
    <td>time</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>num_participants</td>
    <td>integer</td>
    <td>null false</td>
  </tr>

  <tr>
    <td>date</td>
    <td>date</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>participant_id</td>
    <td>integer</td>
    <td>null false, indexed</td>
  </tr>
  <tr>
    <td>event_id</td>
    <td>integer</td>
    <td>null false, indexed</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>null false</td>
  </tr>
</table>

* index on `participant_id`
* index on `event_id`
* index on `participant_id, event_id`

## Reviews
<table>
  <tr>
    <th>Column Name</th>
    <th>Data Type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>null false, primary key</td>
  </tr>
  <tr>
    <td>body</td>
    <td>string</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>rating</td>
    <td>integer</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>reviewer_id</td>
    <td>integer</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>event_id</td>
    <td>integer</td>
    <td>null false, indexed</td>
  </tr>
  <tr>
    <td>reservation_id</td>
    <td>integer</td>
    <td>null false, indexed</td>
  </tr>
  <tr>
    <td>created_at</td>
    <td>datetime</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>updated_at</td>
    <td>datetime</td>
    <td>null false</td>
  </tr>
</table>

* index on `reviewer_id`
* index on `event_id`

## SavedEvents
<table>
  <tr>
    <th>Column Name</th>
    <th>Data Type</th>
    <th>Details</th>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>null false, primary key</td>
  </tr>
  <tr>
    <td>user_id</td>
    <td>integer</td>
    <td>null false</td>
  </tr>
  <tr>
    <td>event_id</td>
    <td>integer</td>
    <td>null false</td>
  </tr>
</table>

* index on `user_id, event_id`



