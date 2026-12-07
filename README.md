# Fix_My_Code_Challenge

**"Fix my code" exercises from the ALX Software Engineering programme: take an existing code base with bugs in it, find the problems and fix them, across Python, JavaScript, Ruby, C and a Rails app.**

## Projects

| Folder | Description |
| --- | --- |
| `0x00-challenge` | Five small buggy programs, one per language, to debug and fix |
| `0x01-challenge` | A Ruby on Rails 5.0 blog application (`blog/`) with posts, comments and Devise authentication |

### 0x00-challenge

| File | Description |
| --- | --- |
| `0-fizzbuzz.py` | FizzBuzz in Python (number taken from the first argument) |
| `1-print_square.js` | Prints a square of `#` characters; the size is the first argument (Node.js) |
| `2-sort.rb` | Sorts the integer arguments in ascending order (Ruby) |
| `3-user.py` | A `User` model in Python (uses `hashlib` and `uuid`) |
| `4-delete_dnodeint/` | C doubly linked list: `delete_dnodeint_at_index`, with `add_dnodeint_end`, `print_dlistint`, `free_dlistint`, `lists.h` and a test `main.c` |

## Run it

```sh
cd 0x00-challenge
python3 0-fizzbuzz.py 15
node 1-print_square.js 4
ruby 2-sort.rb 3 1 2
```

The C exercise:

```sh
cd 0x00-challenge/4-delete_dnodeint
gcc -Wall -Werror -Wextra -pedantic *.c -o delete_dnodeint
./delete_dnodeint
```

The Rails blog (needs Ruby and Bundler; steps are from `0x01-challenge/blog/README.md`):

```sh
cd 0x01-challenge/blog
gem install bundler
bundle install
rails db:migrate RAILS_ENV=development
rails s -b 0.0.0.0 -p 5000
```

## Author

Bereket Zelalem
