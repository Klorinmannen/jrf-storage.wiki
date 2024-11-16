# MySQL
## Synopsis
````
use Projom\Storage\Model\MySQLModel;

class User
{
   use MySQLModel;

   // Abstract method
   public function primaryField(): string
   {
      return 'UserID';
   }
}

$user = new User();

// Add a user
$userID = $user->create($newUser);

// Find that user
$userRecord = $user->find($userID);

// Update that user
$user->update($UserID, $data);

// Delete that user
$user->delete($userID);

// Clone that user
$userRecordClone = $user->clone($userID);

// Filtering on field like %value%
$user->search($field, $value);

// Filtering on $field = $value
$user->get($field, $value);

// Find all records.
$user->all($filters);

$user->count($countField, $filters, $groupByFields);
$user->max($maxField, $filters, $groupByFields);
$user->min($minField, $filters, $groupByFields);
$user->sum($sumField, $filters, $groupByFields);
$user->avg($averageField, $filters, $groupByFields);

$user->paginate($page, $pageSize, $filters);
````
