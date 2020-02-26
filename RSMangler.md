### [RSMangler](https://tools.kali.org/password-attacks/rsmangler) will take a wordlist and perform various manipulations on it similar to those done by John the Ripper the main difference being that it will first take the input words and generate all permutations and the acronym of the words (in order they appear in the file) before it applies the rest of the mangles
***
### **Syntax**
RSMangler: cat depass.txt | rsmangler -m 7 -x 13 --file - >  demangled.txt
* cat depass.txt = original wordslist
* -m 7 = minimum word length
* -x 13 = max word length
* --file - > demangled.txt = redirection to a new mangled words list