A GetAll query always returns a Result.Ok() even on an empty list result

If a functions returns null, then the the return should be Result.Fail()