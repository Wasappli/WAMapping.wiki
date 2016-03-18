## From 0.0.1...3 to 0.0.4+

- The completion block changed on `WAMapper`
`completion:^(NSArray *mappedObjects)` becomes `completion:^(NSArray *mappedObjects, NSError *error)`
- The method for reverse mapping on `WAReverseMapper` was 

`- (NSArray *)reverseMapObjects:(NSArray *)objects fromMapping:(WAEntityMapping *)mapping shouldMapRelationship:(WAReverseMapperShouldMapRelationshipBlock)shouldMapRelationshipBlock` 

and is now

`- (NSArray *)reverseMapObjects:(NSArray *)objects fromMapping:(WAEntityMapping *)mapping shouldMapRelationship:(WAReverseMapperShouldMapRelationshipBlock)shouldMapRelationshipBlock error:(NSError *__autoreleasing *)error`