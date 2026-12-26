# Yet Another Fastbin Client

[![Cross-platform build](https://github.com/Linserin/yet-another-fastbin-cli/actions/workflows/go.yml/badge.svg)](https://github.com/Linserin/yet-another-fastbin-cli/actions/workflows/go.yml)
![Pull Requests Welcome](https://img.shields.io/badge/Pull_Requests-Welcome-blue)

```
	fastbin
		Yet Another CLI Client for https://github.com/jozsefsallai/fastbin-rewritten
		Usage:  /tmp/go-build4146252493/b001/exe/main  [Args] [file]
		Or You can also use pipe to send data to fastbin

           You should specify the server address with the environment variable FASTBIN_ADDR, default is http://localhost:3000

		e.g. echo "Hello World" |  /tmp/go-build4146252493/b001/exe/main
		      /tmp/go-build4146252493/b001/exe/main  -f file.txt
		      /tmp/go-build4146252493/b001/exe/main  -rm abcde
		      /tmp/go-build4146252493/b001/exe/main  -c abcde

	Args:
           -h, --help: Show this help message.
           -f, --file [file]: Upload from a file.
           -j or --json: Output as JSON.
           -rm [secret]: Delete the file with the given secret
           -c, --clone: Clone/Create a snippet with Text Editor, and then upload it to fastbin (vim/nano/...)
               If you pass a key after -c, it will fetch the snippet with that key and open it in the editor for editing.
               If you don't pass a key after -c, it will open an empty editor for you to create a new snippet.
	Repo Addr: https://github.com/Linserin/yet-another-fastbin-cli

```
## Feature
- Use [vipe](https://joeyh.name/code/moreutils/) to clone a snippet from fastbin, edit it, and then upload it back to fastbin.
![Clone Demo](https://github.com/Linserin/yet-another-fastbin-cli/blob/main/clone.gif?raw=true)

Please install via:
```shell
sudo apt install moreutils
```
