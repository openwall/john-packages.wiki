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
$ OMP_NUM_THREADS=$(nproc --all) john --inc ~/o5logon.hash --format=o5logon --max-run=60
Using default input encoding: UTF-8
Loaded 1 password hash (o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64 AES-NI])
Warning: poor OpenMP scalability for this hash type, consider --fork=16
Will run 16 OpenMP threads
Press 'q' or Ctrl-C to abort, 'h' for help, almost any other key for status
0g 0:00:01:00  0g/s 12995Kp/s 12995Kc/s 12995KC/s tnljpg..tg0vl1
Session stopped (max run-time reached)

$ sudo snap refresh
john-the-ripper (edge) 1.9J1+7c8b5e3 from Claudio André (claudioandre-br) refreshed

$ OMP_NUM_THREADS=$(nproc --all) john --inc ~/o5logon.hash --format=o5logon --max-run=60
Using default input encoding: UTF-8
Loaded 1 password hash (o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64])
Warning: poor OpenMP scalability for this hash type, consider --fork=16
Will run 16 OpenMP threads
Press 'q' or Ctrl-C to abort, 'h' for help, almost any other key for status
0g 0:00:01:00  0g/s 9742Kp/s 9742Kc/s 9742KC/s h072abo..h07bun1
``` 