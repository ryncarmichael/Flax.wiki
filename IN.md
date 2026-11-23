IN | In (Read from a port)
:-- | :--
Description | Reads the first byte waiting in the keyboard input stream into the 'A' register or controls operation of specified ports.


Allowed&nbsp;Patterns | Details | BitCode
:-- | :-- | :--:
in | Reads the first byte waiting in the keyboard input stream and stores it in the '**A**' register.  If no byte is waiting, '**0**' is returned. | **33**
in&nbsp;word | Read data from or controls the operation of a specified port in accordance with the function of the specified port.<br><br>In the case of the '**keyBoardBuffer**' it reads the entire buffer into an appropriate '**db**' style variable array. | **34**
in&nbsp;word,&nbsp;word | Read data from or controls the operation of a specified port in accordance with the function of the specific port.<br><br>This version of '**IN**' allows the inclusion of an additional '**word**' for more granular control. | **35**


[Return to Instruction Set Overview](Instruction-Set)