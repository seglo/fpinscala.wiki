```bash

# Clone the fpinscala-tests repository somewhere local on your HDD

seglo@bit:~/source
$ git clone git://github.com/randonom/fpinscala-tests
Cloning into 'fpinscala-tests'...
remote: Counting objects: 2860, done.
remote: Total 2860 (delta 0), reused 0 (delta 0), pack-reused 2860
Receiving objects: 100% (2860/2860), 3.97 MiB | 1.79 MiB/s, done.
Resolving deltas: 100% (868/868), done.
Checking connectivity... done.

# I put mine in my ~/source directory as a sibling to my fpinscala repo I use to complete the exercises

seglo@bit:~/source
$ ls -la | grep fpinscala
drwxrwxr-x 10 seglo seglo 4096 Jun 14 12:42 fpinscala
drwxrwxr-x 10 seglo seglo 4096 Jun 15 22:17 fpinscala-tests

seglo@bit:~/source
$ cd fpinscala

# Add a remote tracking repository

seglo@bit:~/source/fpinscala on master
$ git remote add tests ../fpinscala-tests

seglo@bit:~/source/fpinscala on master
$ git fetch tests
remote: Counting objects: 20, done.
remote: Compressing objects: 100% (11/11), done.
remote: Total 15 (delta 3), reused 0 (delta 0)
Unpacking objects: 100% (15/15), done.
From ../fpinscala-tests
 * [new branch]      master     -> tests/master

# Create a remote tracking branch that tracks the fpinscala-tests repo

seglo@bit:~/source/fpinscala on master
$ git branch tests tests/master
Branch tests set up to track remote branch master from tests.

# Merge tests into your exercises repo

seglo@bit:~/source/fpinscala on master
$ git merge tests
Already up-to-date.

# Run tests (you can also run each spec from within IntelliJ)

seglo@bit:~/source/fpinscala on master [+]
$ sbt test
[info] Loading project definition from /home/seglo/source/fpinscala/project
[info] Set current project to fpinscala (in build file:/home/seglo/source/fpinscala/)
[info] Compiling 2 Scala sources to /home/seglo/source/fpinscala/exercises/target/scala-2.11/test-classes...
[info] ListSpecs
[info] 
[info] 3.1) Result of match expression
[info]   + will match case statement 3 and return 3
[info] 3.2) List tail
[info]   + will return all elements after first
[info]   + will return Nil for list with one element
[info]   + will return Nil for list with no elements
[info] 3.3) List setHead
[info]   + will replace list with new head element
[info]   + will return a list with head element if input list is empty
[info] 
[info] Total for specification ListSpecs
[info] Finished in 52 ms
[info] 6 examples, 0 failure, 0 error
[info] 
[info] GettingStartedSpecs
[info] 
[info] 2.1) Fibonacci sequence
[info]   + is 0 at index 0
[info]   + is 1 at index 1
[info]   + is 8 at index 6
[info] 2.2) isSorted Polymorphic function
[info]   + should return true for empty array
[info]   + should return true for array with 1 element
[info]   + should detect sortedIntArray is sorted correctly
[info]   + should detect unsortedIntArray is not sorted correctly
[info] Other polymorphic HOF's
[info]   + 2.3) curry, add
[info]   + 2.4) uncurry, add
[info]   + 2.5) compose, pass through a value
[info] 
[info] Total for specification GettingStartedSpecs
[info] Finished in 52 ms
[info] 10 examples, 0 failure, 0 error
[info] 
[info] Passed: Total 16, Failed 0, Errors 0, Passed 16
[success] Total time: 9 s, completed Jun 15, 2015 10:35:41 PM

```
