the day is sunny the the
the sunny is is
 2️⃣ Convert spaces to newlines
tr -s ' ' '\n'


📌 tr = translate characters
📌 -s = squeeze repeated spaces into one

Why?
We want one word per line so tools like sort and uniq can work.
the
day
is
sunny
the
the
the
sunny
is
is
now sort

day
is
is
is
sunny
sunny
the
the
the
the



count word freq
uniq -c
1 day
3 is
2 sunny
4 the
5️⃣ Sort by frequency (descending)
4 the
3 is
2 sunny
1 day
6️⃣ Format output
awk '{print $2, $1}'


📌 Swaps columns to match required format:

Output:

the 4
is 3
sunny 2
day 1
the 4
is 3
sunny 2
day 1
