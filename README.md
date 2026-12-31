
version: 1
environment:
  packages: [bash]
checks:
  env-guard:
    cmd: |
      fail=0
      for f in $(find . -type f -name ".env*" ! -name ".env.example" ! -path "./.git/*"); do
        echo "Blocked: $f must not be committed"
        fail=1
      done
      if grep -RInE "BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY|AKIA[0-9A-Z]{16}|ghp_[A-Za-z0-9]{20,}|sk-[A-Za-z0-9]{20,}" --exclude-dir=.git --exclude-dir=.chainguard .; then
        echo "Blocked: possible leaked secret found above"
        fail=1
      fi
      if [ "$fail" = "1" ]; then exit 1; fi
      echo "Env Guard passed: no .env files or leaked secrets found"
