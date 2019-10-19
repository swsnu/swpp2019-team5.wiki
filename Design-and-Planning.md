## Document Revision History

Rev 0.1 2019-10-19 - Working version

## System Architecture

## Design Details

### Database Structure

#### E-R Diagram

#### Model Relations

### View

#### Component

### Services

#### State

#### Actions

### API

| Model | API | GET | POST | PUT | DELETE|
|-------|-----|-----|------|-----|------|
|**User**|/login|X||X|X|
||/logout|X||X|X|
||/signup|X|Create new user|X|X|
|**Outfit**|/outfit|Load all outfits of the current user|Create new outfit|X|X|
||/outfit/:outfit_id|Get detail of selected outfit|X|Edit selected outfit information|Delete selected outfit|
||/outfit/:outfit_id/item|Get item list of selected outfit|Create new item for selected outfit|X|X|
||/outfit/:outfit_id/:item_id|X|X|Edit selected item in relation to the selected outfit|Delete selected item from selected outfit|
|**Item**|/item/:item_id|Get detail of selected item|X|Edit selected item information|Delete selected Item|
||/item/:item_id/outfit|Get outfits that contain the selected item|X|X|X|
||/item/:item_id/tag|Get tag list of selected item|Create new tag for selected item|X|X|
||/item/:item_id/:tag_id|X|X|Edit selected tag in relation to the selected item|Delete selected tag from selected item|
|**Tag**|/tag/:tag_id|Get detail of selected tag|X|Edit selected tag|Delete selected tag|
||/tag/:tag_id/item|Get items that contain the selected tag|X|X|X|

## Planning

### Implementation Plan
|Features|Tasks|Priority|Time(days)|Sprint|Assignees|
|--|--|--|--|--|--|
|Log in|Log in user||||
||Implement social login API||||
|Log out|Log out user||||
|Sign in|Create new user||||
|Browse|Load outfits from database||||
||Route to other components||||
|Upload|Photo upload from filesystem||||
||Make API call for component classification||||
||Map DeepFashion classes to our classification system||||
||Outfit tagging interface||||
||Upload item to database||||
|Search|Component interface design||||
||Autocomplete search query||||
||Search item by tag/outfit by item||||
|Outfit detail|Load information from database||||
||Component interface design||||
|Outfit edit|Edit mode interface (same with tagging interface)||||
||Edit item/tag for all outfits||||
||Edit item/tag only for current outfit||||

### Testing Plan
#### Unit Testing
Front-end (React) unit testing will be conducted through Jest and Enzyme. Back-end (Django) will be tested with the default python unit test module. We aim for code coverage to be >80% in all occasions.
#### Functional Testing
API functionalities will be tested through the same frameworks (Jest, Enzyme, Python Unit Test), also utilizing mock data to emulate database behavior
#### Integration Testing
We will use Travis CI for integration testing.

### Deployment

