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

### Using Cloud servers
```sh
# CPU
AMD EPYC 7763 64-Core Processor

# Tests:
sleep 5
OMP_NUM_THREADS=$(nproc --all) john --test=10 --format=o5logon; sleep 5
john --test=10 --format=o5logon; sleep 5
john ~/o5logon.hash --incremental --max-run=100 || true; sleep 5
john ~/o5logon.hash --incremental --max-run=100 --fork=$(nproc) || true; sleep 5
```


YASM:
```sh
Will run 4 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (4xOMP) DONE
Many salts:	24406K c/s real, 6453K c/s virtual
Only one salt:	21379K c/s real, 5389K c/s virtual

Will run 4 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (4xOMP) DONE
Many salts:	30108K c/s real, 7572K c/s virtual
Only one salt:	21929K c/s real, 5496K c/s virtual

Warning: poor OpenMP scalability for this hash type, consider --fork=4
[...]
0g 0:00:01:40  0g/s 18137Kp/s 18137Kc/s 18137KC/s dcabeasi..dcablls7
Session stopped (max run-time reached)

Press Ctrl-C to abort, or send SIGUSR1 to john process for status
2 0g 0:00:01:40  0g/s 6534Kp/s 6534Kc/s 6534KC/s phildmcb..philbcf5
4 0g 0:00:01:40  0g/s 6484Kp/s 6484Kc/s 6484KC/s slpvaa..slpvmo
1 0g 0:00:01:40  0g/s 6528Kp/s 6528Kc/s 6528KC/s rolcybob..rolcymui
3 0g 0:00:01:40  0g/s 6549Kp/s 6549Kc/s 6549KC/s tasv1d87..tasvorni
Session stopped (max run-time reached)
``` 

Intrinsics:
```sh
Will run 4 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (4xOMP) DONE
Many salts:	14365K c/s real, 3792K c/s virtual
Only one salt:	14412K c/s real, 3612K c/s virtual

Will run 4 OpenMP threads
Benchmarking: o5logon, Oracle O5LOGON protocol [SHA1 AES 32/64]... (4xOMP) DONE
Many salts:	18483K c/s real, 4638K c/s virtual
Only one salt:	14761K c/s real, 3713K c/s virtual
Session stopped (max run-time reached)

Warning: poor OpenMP scalability for this hash type, consider --fork=4
[...]
0g 0:00:01:40  0g/s 12791Kp/s 12791Kc/s 12791KC/s yekes3..yekuh8
Session stopped (max run-time reached)

Press Ctrl-C to abort, or send SIGUSR1 to john process for status
2 0g 0:00:01:40  0g/s 4218Kp/s 4218Kc/s 4218KC/s dh7kks1..dh7k199
4 0g 0:00:01:40  0g/s 4215Kp/s 4215Kc/s 4215KC/s adguntor..adgungrt
3 0g 0:00:01:40  0g/s 4239Kp/s 4239Kc/s 4239KC/s aku2kr2..aku2rb0
1 0g 0:00:01:40  0g/s 4230Kp/s 4230Kc/s 4230KC/s tirl0en..tirggz7
Session stopped (max run-time reached)
``` 

Intel(R) Xeon(R) Platinum 8375C CPU @ 2.90GHz
```sh
# Only cracking, nproc returns 2
sudo snap refresh john-the-ripper --revision=686 # YASM

Warning: poor OpenMP scalability for this hash type, consider --fork=2
[...]
0g 0:00:01:40  0g/s 8348Kp/s 8348Kc/s 8348KC/s py07h5..py02sl
Session stopped (max run-time reached)

Node numbers 1-2 of 2 (fork)
2 0g 0:00:01:40  0g/s 4644Kp/s 4644Kc/s 4644KC/s auxm17e..auxbmf0
1 0g 0:00:01:40  0g/s 4652Kp/s 4652Kc/s 4652KC/s 7my6y5..7my6we
Session stopped (max run-time reached)

# -------------------
sudo snap refresh john-the-ripper --revision=688 # mbed (Intrinsics)

Warning: poor OpenMP scalability for this hash type, consider --fork=2
[...]
0g 0:00:01:40  0g/s 5904Kp/s 5904Kc/s 5904KC/s secefogg..secrydru
Session stopped (max run-time reached)

Node numbers 1-2 of 2 (fork)
2 0g 0:00:01:40  0g/s 3321Kp/s 3321Kc/s 3321KC/s gaampo2..gaady0)
1 0g 0:00:01:40  0g/s 3329Kp/s 3329Kc/s 3329KC/s tumb1913..tumb1059
Session stopped (max run-time reached)
```

### After Improvements

```sh
# ### AMD EPYC 7763 64-Core Processor

john-the-ripper (candidate) 1.9J1+250498b from Claudio André (claudioandre-br) refreshed
Channel latest/stable for john-the-ripper is closed; temporarily forwarding to candidate.

Warning: poor OpenMP scalability for this hash type, consider --fork=4
0g 0:00:01:40  0g/s 13012Kp/s 13012Kc/s 13012KC/s ac4l0l3..aalus67

Node numbers 1-4 of 4 (fork)
3 0g 0:00:01:40  0g/s 4392Kp/s 4392Kc/s 4392KC/s tkbkur2..tkbkuan
4 0g 0:00:01:40  0g/s 4362Kp/s 4362Kc/s 4362KC/s 21m93505..21m93675
1 0g 0:00:01:40  0g/s 4390Kp/s 4390Kc/s 4390KC/s am5zhw..abcdx4
2 0g 0:00:01:40  0g/s 4365Kp/s 4365Kc/s 4365KC/s suglyjen..suglyc26

# ### Intel(R) Xeon(R) Platinum 8375C CPU @ 2.90GHz

john-the-ripper (candidate) 1.9J1+250498b from Claudio André (claudioandre-br) refreshed
Channel latest/stable for john-the-ripper is closed; temporarily forwarding to candidate.

Warning: poor OpenMP scalability for this hash type, consider --fork=2
0g 0:00:01:40  0g/s 6600Kp/s 6600Kc/s 6600KC/s to0sci..to0vol

Node numbers 1-2 of 2 (fork)
2 0g 0:00:01:40  0g/s 3662Kp/s 3662Kc/s 3662KC/s nukki84..nukka84
1 0g 0:00:01:40  0g/s 3675Kp/s 3675Kc/s 3675KC/s lt3e7..ltr0e
```

Evaluate john-the-ripper 1.9J1+07110d8: # revision 691
```sh
# AMD EPYC 7763 64-Core Processor
=> 1
0g 0:00:01:40  0g/s 14513Kp/s 14513Kc/s 14513KC/s ox5d98..ox5yjg

=> 2
3 0g 0:00:01:40  0g/s 5066Kp/s 5066Kc/s 5066KC/s ccpt6/9..ccptrso
2 0g 0:00:01:40  0g/s 5041Kp/s 5041Kc/s 5041KC/s ev7f226..ev7f2WE
1 0g 0:00:01:40  0g/s 5067Kp/s 5067Kc/s 5067KC/s lempouils..lemmy1957
4 0g 0:00:01:40  0g/s 5015Kp/s 5015Kc/s 5015KC/s pym0mum..pymsht5

# Intel(R) Xeon(R) Platinum 8375C CPU @ 2.90GHz
=> 1
0g 0:00:01:40  0g/s 7068Kp/s 7068Kc/s 7068KC/s jbtr95..jbt5t6

=> 2
2 0g 0:00:01:40  0g/s 3729Kp/s 3729Kc/s 3729KC/s nbnshms..nbnsoth
1 0g 0:00:01:40  0g/s 3734Kp/s 3734Kc/s 3734KC/s couch3la..coucabud
```