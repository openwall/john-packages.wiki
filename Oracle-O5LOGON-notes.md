Using YASM:
```sh
$ john | head -1 # YASM
John the Ripper 1.9.0-jumbo-1+bleeding-7df682c6da 2024-11-27 02:27:42 +0100 OMP [linux-gnu 64-bit x86_64 AVX2 AC]

$ OMP_NUM_THREADS=$(grep -m1 'cpu cores' /proc/cpuinfo |  awk '{print $4}') john --test --format=o5logon
Will run 4 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (4xOMP) DONE
Many salts:	24416K c/s real, 6104K c/s virtual
Only one salt:	15179K c/s real, 3794K c/s virtual

$ OMP_NUM_THREADS=$(nproc) john --test --format=o5logon
Will run 8 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (8xOMP) DONE
Many salts:	29532K c/s real, 3714K c/s virtual
Only one salt:	16596K c/s real, 2086K c/s virtual

$ OMP_NUM_THREADS=$(nproc --all) john --test --format=o5logon
Will run 16 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (16xOMP) DONE
Many salts:	33832K c/s real, 5165K c/s virtual
Only one salt:	24477K c/s real, 4766K c/s virtual
```

Using ASM from mbedTLS library:
```sh
$ john | head -1 # mbed library
John the Ripper 1.9.0-jumbo-1+bleeding-b3bd5ea707 2024-12-01 03:06:08 +0100 OMP [linux-gnu 64-bit x86_64 AVX2 AC]

$ OMP_NUM_THREADS=$(grep -m1 'cpu cores' /proc/cpuinfo |  awk '{print $4}') john --test --format=o5logon
Will run 4 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (4xOMP) DONE
Many salts:	16941K c/s real, 4240K c/s virtual
Only one salt:	12390K c/s real, 3113K c/s virtual

$ OMP_NUM_THREADS=$(nproc) john --test --format=o5logon
Will run 8 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (8xOMP) DONE
Many salts:	17256K c/s real, 2200K c/s virtual
Only one salt:	11984K c/s real, 1509K c/s virtual

$ OMP_NUM_THREADS=$(nproc --all) john --test --format=o5logon
Will run 16 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (16xOMP) DONE
Many salts:	20997K c/s real, 3467K c/s virtual
Only one salt:	14221K c/s real, 2935K c/s virtual
```

Best:

```sh
$ sudo snap refresh john-the-ripper --revision=687 # mbed (ASM)

$ OMP_NUM_THREADS=$(nproc --all) john --test --format=o5logon
Will run 16 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (16xOMP) DONE
Many salts:	26001K c/s real, 3829K c/s virtual
Only one salt:	20117K c/s real, 3562K c/s virtual

$ sudo snap refresh john-the-ripper --revision=686 # YASM

$ OMP_NUM_THREADS=$(nproc --all) john --test --format=o5logon
Will run 16 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (16xOMP) DONE
Many salts:	34390K c/s real, 5294K c/s virtual
Only one salt:	24412K c/s real, 4824K c/s virtual
```

Intrinsics (revision 688)
```sh
$ john | head -1
John the Ripper 1.9.0-jumbo-1+bleeding-7c8b5e3de5 2024-12-05 03:30:14 +0100 OMP [linux-gnu 64-bit x86_64 AVX2 AC]

$ OMP_NUM_THREADS=$(grep -m1 'cpu cores' /proc/cpuinfo |  awk '{print $4}') john --test --format=o5logon
Will run 4 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (4xOMP) DONE
Many salts:	16924K c/s real, 4231K c/s virtual
Only one salt:	13475K c/s real, 3368K c/s virtual

$ OMP_NUM_THREADS=$(nproc) john --test --format=o5logon
Will run 8 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (8xOMP) DONE
Many salts:	23879K c/s real, 3017K c/s virtual
Only one salt:	14909K c/s real, 1873K c/s virtual

$ OMP_NUM_THREADS=$(nproc --all) john --test --format=o5logon
Will run 16 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (16xOMP) DONE
Many salts:	22609K c/s real, 3055K c/s virtual
Only one salt:	16908K c/s real, 2856K c/s virtual
``` 

### Cracking
```sh
# Revision 686
$ OMP_NUM_THREADS=$(nproc --all) john ~/o5logon.hash --format=o5logon --max-run=60
Using default input encoding: UTF-8
Loaded 1 password hash (o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64 AES-NI])
Warning: poor OpenMP scalability for this hash type, consider --fork=16
Will run 16 OpenMP threads
Note: Passwords longer than 10 [worst case UTF-8] to 32 [ASCII] rejected
Proceeding with single, rules:Single
Press 'q' or Ctrl-C to abort, 'h' for help, almost any other key for status
Almost done: Processing the remaining buffered candidate passwords, if any.
Proceeding with wordlist:/snap/john-the-ripper/current/bin/password.lst
Enabling duplicate candidate password suppressor
Disabling duplicate candidate password suppressor
0g 0:00:01:00 4.62% 2/3 (ETA: 04:40:35) 0g/s 3758Kp/s 3758Kc/s 3758KC/s football1221w..zachisgayw
Session stopped (max run-time reached)

$ sudo snap refresh
john-the-ripper (edge) 1.9J1+7c8b5e3 from Claudio André (claudioandre-br) refreshed

$ OMP_NUM_THREADS=$(nproc --all) john ~/o5logon.hash --format=o5logon --max-run=60
Using default input encoding: UTF-8
Loaded 1 password hash (o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64])
Warning: poor OpenMP scalability for this hash type, consider --fork=16
Will run 16 OpenMP threads
Note: Passwords longer than 10 [worst case UTF-8] to 32 [ASCII] rejected
Proceeding with single, rules:Single
Press 'q' or Ctrl-C to abort, 'h' for help, almost any other key for status
Almost done: Processing the remaining buffered candidate passwords, if any.
Proceeding with wordlist:/snap/john-the-ripper/current/bin/password.lst
Enabling duplicate candidate password suppressor
Disabling duplicate candidate password suppressor
0g 0:00:01:00 4.03% 2/3 (ETA: 04:45:49) 0g/s 3261Kp/s 3261Kc/s 3261KC/s 66160034..basils134
Session stopped (max run-time reached)
``` 