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