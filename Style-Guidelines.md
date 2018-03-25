# Style Guidelines

## Naming
### Files

| **Type**         | **Format**                               |
|------------------|------------------------------------------|
| Models           | (ModelName).swift                        |
| Views            | (ViewName)View.swift                     |
| Cells            | (CellName)Cell.swift                     |
| Headers          | (HeaderName)HeaderView.swift                 |
| View Controllers | (ViewControllerName)ViewController.swift |
| Services         | (ServiceName)Service.swift               |
| Extensions       | (ClassName)+Shared.swift                 |
| Helpers          | (HelperName)Helper.swift                 |

## Organization
### Files 


### Folders
-- Project <br/>
-- -- AppDelegate.swift <br/>
-- -- Models <br/>
-- -- Views <br/>
-- -- -- Cells <br/>
-- -- -- -- Table View Cells <br/>
-- -- -- -- Collection View Cells <br/>
-- -- -- Headers <br/>
-- -- -- Components <br/>
-- -- Controllers <br/>
-- -- -- -- Onboarding <br/>
-- -- Services <br/>
-- -- Extensions <br/>
-- -- Helpers <br/>
-- -- Supporting <br/>

### Shared Styles
We always maintain shared style files for UIFont and UIColor. Make sure to adhere to the following naming conventions:

**UIFont** - In TitleCase: _(FontSize)(FontName)(FontWeight)

Example: _12ProximaRegular

**UIColor** - In camelCase: (appName)(colorName)

Example: responseBlack
