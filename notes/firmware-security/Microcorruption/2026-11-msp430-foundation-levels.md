# Foundational Levels
## 1. tutorial

This level is meant as an introduction to the debugger and how levels are structured. It expects a password to open the locked door.

```asm
4438 <main>
4438:  3150 9cff      add	#0xff9c, sp ; Sets stack by subtracting 0x64
4444:  0f41           mov	sp, r15     ; Sets buffer destination for password
4446:  b012 7a44      call	#0x447a <get_password>
444a:  0f41           mov	sp, r15     ; Sets buffer source of password
444c:  b012 8444      call	#0x4484 <check_password>
4450:  0f93           tst	r15         ; Check return value
4452:  0520           jnz	$+0xc <main+0x26>

4484 <check_password> ; Loop over input counting it's length including termination  character `'\0'`, then later compare it to a constant value and set return value accordingly
```

Note, because stack grows downward towards `.code` for full input size the termination character `'\0'` will overwrite the first byte of program code at address 0x4400

Strict sizes should be enforced and using of w ^ x principle.

---

## 2. New Orleans

This is the first real level. As the level before it expects a password to open the lock.

The main vulnerability is hardcoded secrets.

```asm
44bc <check_password> ; Checks password validity and set return value accordingly
```

Secrets should be protected and inaccessible outside of the executing program by any means.

Using a strong hash function and hardware backed security to secure secrets.

---

## 3. Sydney

Again hardcoded secrets inside the binary just like the level before it.

Obfuscating passwords inside instruction still insecure.

Same as above, store secrets as hashes or use hardware baked secure device.

---

## 4. Hanoi

Expects a password to unlock the door

```asm
4454 <test_password_valid> ; triggers SW interrupt to check for password validity setting returning result in the stack
...
4520 <login>
...
4534:  3e40 1c00      mov	#0x1c, r14
4538:  3f40 0024      mov	#0x2400, r15
453c:  b012 ce45      call	#0x45ce <getsn> ; getsn(0x2400, 0x1c) <= note the max input length
```

Although the program prompts for a password between 8-16 but it can take up to 0x1c bytes making it possible to overwrite the check byte that bypass checking logic.

Taking input from user safely (using safe functions with the right parameters) and sanitizing input is important for the security and logic of the program.

---

## 5. Cusco

Expects a password to unlock the door

```asm
4452 <test_password_valid> ; Same function as previous level
...
4500 <login>
...

450c:  3f40 9c44      mov	#0x449c "Remember: passwords are between 8 and 16 characters.", r15

4514:  3e40 3000      mov	#0x30, r14
4518:  0f41           mov	sp, r15
451a:  b012 9645      call	#0x4596 <getsn> ; getsn(sp, 0x30)  <= note the max input length
```

Again, the program prompts for a password between 8-16 but it can take up to 0x30 bytes overflowing the stack allowing function return address overwriting making it possible to alter the flow of the program.

Match strict input limit with available buffer size and enable stack canaries when supported.

---

## 6. Reykjavik

Program expects a password to unlock the lock.

Doing a static analysis using *ghidra* to inspect the `enc` function RC4 algorithm can be identified, with a little clean-up here is decompiled code:

```c
void enc(char *buf,int len)
{
  byte bVar1;
  byte bVar2;
  uint uVar3;
  byte *pbVar4;
  int iVar5;
  uint uVar6;
  
  iVar5 = 0;
  do
  {
    /* Initiating SBox, SBox @ 0x247c w/ length 0x100 bytes */
    sBox[iVar5] = (byte)iVar5;
    iVar5 = iVar5 + 1;
  } while (iVar5 != 0x100);
  pbVar4 = sBox;
  uVar6 = 0;
  uVar3 = 0;
  do
  {
    /* Mixing key */
    uVar6 = (int)(char)RC4_Key[uVar3 & 0xf] + *pbVar4 + uVar6 & 0xff;
    bVar1 = sBox[uVar6];
    sBox[uVar6] = *pbVar4;
    *pbVar4 = bVar1;
    uVar3 = uVar3 + 1;
    pbVar4 = pbVar4 + 1;
  } while (uVar3 != 0x100);
  uVar3 = 0;
  uVar6 = 0;
  /* Encrypting/Decrypting buffer */
  for (; len != 0; len = len + -1)
  {
    uVar6 = uVar6 + 1 & 0xff;
    bVar1 = sBox[uVar6];
    uVar3 = (uint)(byte)(bVar1 + (char)uVar3);
    pbVar4 = sBox + uVar3;
    bVar2 = *pbVar4;
    *pbVar4 = bVar1;
    sBox[uVar6] = bVar2;
    *buf = *buf ^ sBox[(byte)(*pbVar4 + bVar2)];
    buf = buf + 1;
  }
  return;
}
```

The program copying encrypted code:

```asm
440e <__do_copy_data> ; Copies 0x7c words from 0x4538 to 0x2400
...
4446:  b012 8644      call	#0x4486 <enc> ; enc(0x2400, 0xf8) note 0xf8 = (0x7c * 2)
444a:  b012 0024      call	#0x2400       ; Calls decrypted code
```

Note, RC4 is a stream cipher so encryption/decryption use same function. Also setting a breakpoint at 0x444a an inspecting memory will show the decrypted bytes and can be decompiled in *ghidra*.

Here, we have a cryptographic key embedded in plaintext in binary with the encrypted code. Also the decrypted code also include hardcoded password.

Cryptographic keys should be stored securely on devices so not be available for attackers to decrypt code as shown here. Also RC4 with it's weak key scheduling is not recommended to be used.

---
