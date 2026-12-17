root@ubuntu:~$ git config --global user.name "Nguyen Van A"
root@ubuntu:~$ git config --global user.email "nguyenvana@examble.com"
root@ubuntu:~$ git config --global init.defaultBranch main
root@ubuntu:~$ mkdir du-an-staging
root@ubuntu:~$ cd du-an-staging
root@ubuntu:~/du-an-staging$ git init
Initialized empty Git repository in /root/du-an-staging/.git/
root@ubuntu:~/du-an-staging$ echo "# Du an quan lt ma nguon" > README.md 
root@ubuntu:~/du-an-staging$ git status 
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md

nothing added to commit but untracked files present (use "git add" to track)
root@ubuntu:~/du-an-staging$ git add README.md 
root@ubuntu:~/du-an-staging$ git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   README.md

root@ubuntu:~/du-an-staging$ echo "console.log('Ung dung khoi chay');" > app.js 
root@ubuntu:~/du-an-staging$ echo "Huong dan su dung" > guide.txt
root@ubuntu:~/du-an-staging$ echo "Cap nhat noi dung README" >> README.md
root@ubuntu:~/du-an-staging$ git add .
root@ubuntu:~/du-an-staging$ git status -s
A  README.md
A  app.js
A  guide.txt
root@ubuntu:~/du-an-staging$ git commit -m "Khoi tao du an voi tep README, app.js va guide.txt"
[main (root-commit) 817a075] Khoi tao du an voi tep README, app.js va guide.txt
 3 files changed, 4 insertions(+)
 create mode 100644 README.md
 create mode 100644 app.js
 create mode 100644 guide.txt
root@ubuntu:~/du-an-staging$ git log --oneline
817a075 (HEAD -> main) Khoi tao du an voi tep README, app.js va guide.txt
root@ubuntu:~/du-an-staging$ git  config --global core.editor "nano"
root@ubuntu:~/du-an-staging$ echo "function tingTong(a, b) {return a + b; }" >> app.js 
root@ubuntu:~/du-an-staging$ giy add app.js
Command 'giy' not found, did you mean:
  command 'git' from deb git (1:2.43.0-1ubuntu7.3)
  command 'gid' from deb id-utils (4.6.28-20200521ss15dab)
  command 'gie' from deb proj-bin (9.3.1-1)
  command 'gio' from deb libglib2.0-bin (2.80.0-6ubuntu3.8)
  command 'gir' from deb gir-rust-code-generator (0.18.3-1)
Try: apt install <deb name>
root@ubuntu:~/du-an-staging$ git commit
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   app.js

no changes added to commit (use "git add" and/or "git commit -a")
root@ubuntu:~/du-an-staging$ git add app.js
root@ubuntu:~/du-an-staging$ git commit
[main 08a96e4] Bo sung ham tinhTong trong app.js Ham tinhTong nhan vao 2 tham so va tra tong cua chung
 1 file changed, 1 insertion(+)
root@ubuntu:~/du-an-staging$ echo "//Them ghi chu cho ham tinh tong" >> app.js
root@ubuntu:~/du-an-staging$ git commit -a -m "Bo sung chu thich ro rang cho ham tinhTong"
[main 46ed1ee] Bo sung chu thich ro rang cho ham tinhTong
 1 file changed, 1 insertion(+)
root@ubuntu:~/du-an-staging$ echo "Cau hinh moi truong" > config.json
root@ubuntu:~/du-an-staging$ git add config.json
root@ubuntu:~/du-an-staging$ git commit --amend -m "Bo sung chu thich cho app.js va kem them tep config.json"
[main bbe7266] Bo sung chu thich cho app.js va kem them tep config.json
 Date: Thu Dec 17 11:23:19 2026 +0000
 2 files changed, 2 insertions(+)
 create mode 100644 config.json
root@ubuntu:~/du-an-staging$ git log -n 2 --stat 
commit bbe7266076be0fa3a4c8be84470b807b2fecf8cd (HEAD -> main)
Author: Nguyen Van A <nguyenvana@examble.com>
Date:   Thu Dec 17 11:23:19 2026 +0000

    Bo sung chu thich cho app.js va kem them tep config.json

 app.js      | 1 +
 config.json | 1 +
 2 files changed, 2 insertions(+)

commit 08a96e4c9ebdfc65b6bbe33da4bbda6ff98d1ecb
Author: Nguyen Van A <nguyenvana@examble.com>
Date:   Thu Dec 17 11:19:41 2026 +0000

    Bo sung ham tinhTong trong app.js
    Ham tinhTong nhan vao 2 tham so va tra tong cua chung

 app.js | 1 +
 1 file changed, 1 insertion(+)
root@ubuntu:~/du-an-staging$ mkdir src 
root@ubuntu:~/du-an-staging$ echo "<h1>Trang chu</h1> src/index.html
> 
> echo "body { color: red; }" > src/style.css
> ^C
root@ubuntu:~/du-an-staging$ echo "body { color: red; }" > src/style.css
root@ubuntu:~/du-an-staging$ git add src/index.html
fatal: pathspec 'src/index.html' did not match any files
root@ubuntu:~/du-an-staging$ echo "<h1>Trang chu</h1>" > src/index.html
root@ubuntu:~/du-an-staging$ echo "body { color: red; }" > src/style.css
root@ubuntu:~/du-an-staging$ git add srv/index.html
fatal: pathspec 'srv/index.html' did not match any files
root@ubuntu:~/du-an-staging$ git add src/index.html
root@ubuntu:~/du-an-staging$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   src/index.html

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        src/style.css

root@ubuntu:~/du-an-staging$ git commit -m "Add iindex.html file in src directory"
[main 36b6b9c] Add iindex.html file in src directory
 1 file changed, 1 insertion(+)
 create mode 100644 src/index.html
root@ubuntu:~/du-an-staging$ git add src/style.css
root@ubuntu:~/du-an-staging$ git commit -m "Add style.css file in src directory"
[main 2198009] Add style.css file in src directory
 1 file changed, 1 insertion(+)
 create mode 100644 src/style.css
root@ubuntu:~/du-an-staging$ git log --stat
commit 21980093efd893d6c257f091f6e53aad09177145 (HEAD -> main)
Author: Nguyen Van A <nguyenvana@examble.com>
Date:   Thu Dec 17 11:34:58 2026 +0000

    Add style.css file in src directory

 src/style.css | 1 +
 1 file changed, 1 insertion(+)

commit 36b6b9c5844324b014720a28e21aa530d5718efe
Author: Nguyen Van A <nguyenvana@examble.com>
Date:   Thu Dec 17 11:33:26 2026 +0000

    Add iindex.html file in src directory

 src/index.html | 1 +
 1 file changed, 1 insertion(+)

commit bbe7266076be0fa3a4c8be84470b807b2fecf8cd
Author: Nguyen Van A <nguyenvana@examble.com>
Date:   Thu Dec 17 11:23:19 2026 +0000

    Bo sung chu thich cho app.js va kem them tep config.json

 app.js      | 1 +
 config.json | 1 +
 2 files changed, 2 insertions(+)

commit 08a96e4c9ebdfc65b6bbe33da4bbda6ff98d1ecb
Author: Nguyen Van A <nguyenvana@examble.com>
Date:   Thu Dec 17 11:19:41 2026 +0000

    Bo sung ham tinhTong trong app.js
    Ham tinhTong nhan vao 2 tham so va tra tong cua chung

 app.js | 1 +
 1 file changed, 1 insertion(+)

commit 817a0759caddc05e6f8c2a90a3a921654ada9209
Author: Nguyen Van A <nguyenvana@examble.com>
Date:   Thu Dec 17 11:16:26 2026 +0000

    Khoi tao du an voi tep README, app.js va guide.txt

 README.md | 2 ++
 app.js    | 1 +
 guide.txt | 1 +
 3 files changed, 4 insertions(+)
root@ubuntu:~/du-an-staging$ 
