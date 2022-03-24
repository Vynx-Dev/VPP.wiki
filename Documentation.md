Official Documentation for V++
Commands:
VAR
AND
OR
XOR
NAND
NOT
IF
ELIF
ELSE
FOR
TO
STEP
WHILE
FUN
THEN
END
RETURN
CONTINUE
BREAK
# 1 - Oopify
Example: FUN oopify(prefix) -> prefix + oop The "oop" is the prefix, so you can use it like this: FOR i = 0 TO 5 THEN
	PRINT(join(map(["l", "sp"], oopify), ", "))
END
however this code is for use with "join", please check below
# 2 - Join
Simple "Join" statement.
FUN join(elements, separator)
	VAR result = ""
	VAR len = LEN(elements)

	FOR i = 0 TO len THEN
		``VAR result = result + elements/i
		``IF i != len - 1 THEN VAR result = result + separator
	END

	RETURN result
END
This code makes a separator (will be shown later in the documentation)
3 - Map
"Map" statement.
FUN map(elements, func)
	VAR new_elements = []

	FOR i = 0 TO LEN(elements) THEN
		APPEND(new_elements, func(elements/i))
	END

	RETURN new_elements
END
Appends a function to an element
# 4 - Print
I think you should know what this does lol
# 5 - End
End is pretty simple, it stops the code.
# 6 - Actually running the code
Running the code is pretty simple, first start the shell then type RUN("FILENAME.vpp"), replace the word FILENAME with your filename of your code