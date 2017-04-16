Welcome to the haskell_lunch wiki!

Short solution for pangram:

```haskell
import Data.Char (toLower)

alphabet :: String
alphabet =
  ['a'..'z']

isPangram :: String -> Bool
isPangram text =
  all (isIn normed) alphabet
  where
    normed = fmap toLower text
    isIn = flip elem
```