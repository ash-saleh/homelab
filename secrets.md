The problem

Configs that use passwords have to be in Git, or a machine can't be rebuilt from the repo. But a password committed in plain text can be read by anyone who ever gets the repo, and it stays in the history forever, even after the file is deleted.
age: the key pair

    age uses public-key encryption. It generates a pair of keys: a secret key, which stays on the laptop and is never shared, and a public key, which can go anywhere, including this repo.
    Anything encrypted to the public key can be decrypted only with the matching secret key.
    The secret key is a large number s, and the public key is P = s·G, where G is a fixed point on an elliptic curve. Computing P from s is fast. Recovering s from P means solving the elliptic curve discrete logarithm problem, which is infeasible.
    On its own, age encrypts whole files into unreadable binary, which is awkward for config files: git diff shows nothing useful.

SOPS: encrypting the values

    SOPS works on structured files (YAML, JSON, .env) and encrypts only the values, leaving the names readable. git diff shows which secret changed, not what it changed to.
    It uses two layers, which is called envelope encryption:
        SOPS generates a random data key for the file and encrypts every value with it, using AES, where the same key both encrypts and decrypts.
        It encrypts the data key itself to the age public key, and stores the result in the sops section at the bottom of the file.
    To decrypt, SOPS uses the age secret key to unlock the data key, then the data key to unlock the values. Each age key gets its own encrypted copy of the same data key, so adding a key doesn't mean re-encrypting the values.
    A checksum (mac) covers every value, so a tampered file refuses to decrypt.
    .sops.yaml at the root of the repo tells SOPS which public keys to encrypt to, based on the file's path. Anything under secrets/ is encrypted to the laptop's key.

gitleaks: the check before each commit

    gitleaks reads text and looks for things shaped like secrets: known formats such as tokens and private keys, and long strings random enough to be keys.
    It runs as a pre-commit hook. Git runs .githooks/pre-commit before each commit, and if gitleaks finds anything, the commit is aborted.
    It's a safety net, not the plan. Ordinary passwords made of words can slip past, it doesn't scan images, and git commit --no-verify skips it. The rule is that secrets only ever go into secrets/, through sops edit.

Day to day
Task	Command
Create or edit a secrets file	sops edit secrets/<name>.yaml
Print a whole file decrypted	sops decrypt secrets/<name>.yaml
Print one value	sops decrypt --extract '["<key>"]' secrets/<name>.yaml
Generate a password	openssl rand -base64 24
Scan the whole history before making the repo public	gitleaks git

sops edit decrypts into a temporary copy, opens it in Neovim and re-encrypts it on save, so the plaintext never lands in the repo.
On a new clone

    Install the tools: sudo pacman -S age sops gitleaks
    Restore the age secret key from its backup to ~/.config/sops/age/keys.txt, then chmod 600 it.
    Turn on the hook, which Git doesn't do by itself: git config core.hooksPath .githooks

Kept outside the homelab

These are needed to recover from a disaster, so they can't live only inside the system they recover:

    The age secret key. Without it, every file in secrets/ is unreadable.
    The Borg passphrase (from Phase 5). Without it, the offsite backup can't be decrypted.

