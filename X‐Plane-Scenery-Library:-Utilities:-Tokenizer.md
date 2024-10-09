# Overview:
Single function call that tokenizes a string, splitting off given delimiters.
 - UTF-8 safe (but delimiters cannot be UTF-8 characters)
 - Platform independent
# Source:
**Defined:** X-PlaneSceneryLibrary.lib

**Declared:** Tokenizer.h

**Included in:**
- X-PlaneSceneryLibraryUtils.h
- X-PlaneSceneryLibraryParsers.h
# Function Header:
std::vector\<std::string\> Tokenizer::TokenizeString(std::string& InString, std::vector\<char\> DelimitingChars)
# Arguments:
- **InString:** The string to tokenize. Passed by reference but not modified.
- **DelimitingChars:** A vector containing chars that act as delimiters. Passed by copy, not modified.
# Returns:
- A vector of individual tokens