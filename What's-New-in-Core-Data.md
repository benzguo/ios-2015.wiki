#### `NSManagedObject`
* `hasPersistentChangedValues`
* `objectIDsForRelationshipNamed`

#### `NSManagedObjectContext`
* `refreshAllObjects`
  * preserves unsaved changes
  * managed object references remain valid
* `mergeChangesFromRemoteContextSave`
  * better for changes from different coordinators
  * fetches latest row data
  * handles ordering with nested contexts
* `shouldDeleteInaccessibleFaults`
  * core data is unable to fulfill a fault when data is deleted underneath a reference
  * core data now defaults to deleting faults

#### `NSPersistentStoreCoordinator`
* `destroyPersistentStoreAtURL`
* `replacePersistentStoreAtURL`

#### Unique constraints
* Find or create pattern
  * if exists -> update, else -> create
* With unique constraints: enforce unique attributes across all instances
* Best for values that are unmodified after object creation
  * changing them can result in conflicts
  * address using recovery methods in merge policy

#### Deleting multiple objects: `NSBatchDeleteRequest`
* Before, deleting objects required:
  * fetching some objects
  * marking each object for deletion
  * saving the changes
* You shouldn't have to load objects into memory just to delete them
* similar to `NSBatchUpdateRequest`
* Limitations
  * changes not reflected in context
  * not all validation rules enforced
  * no object notifications

#### Model caching
* NSManagedObjectModel copied to store
* Automatically updates existing stores
* Lightweight migrations fetch the model from the store
* Limitations
  * cached model is not available to explicit migrations

#### API Modernization
* `nonnull`, `nullable`, `null_resettable`
* `__kindof` allows for easier casting

#### Generated subclasses
* now use categories/extensions! 
  * `Subclass+NSManagedProperties.h`

#### Performance
* Relationship Faults instrument
  * prefetch objects you're going to use to prevent cache misses
* Fetch instrument
  * For large fetches, add a `fetchBatchSize` to your `NSFetchRequest`
* SQLite spelunking
  * add flag `-com.apple.CoreData.SQLDebug 1`
  * get SQLite query
  * `$ sqlite3 path/to/db.sqlite`
  * `sqlite> EXPLAIN QUERY PLAN [QUERY]`
  * add compound index in model editor to avoid GROUP_BY
* Get off the main thread
  * Private queue context or
  * `NSAsynchronousFetchRequest`

