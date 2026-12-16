# Challenge: Investigate Web Attack (Access Log Analysis)

**Analyst:** Yakup Efe Çelebi
**Type:** Raw web server log analysis (LetsDefend challenge, solved 7/7)
**Category:** Web Attack / Multi-stage intrusion
**Evidence:** a single Apache `access.log`, a little over 12,500 lines

> This writeup documents the method, not the answer key. Tool names, attack
> names, payloads and the outcome of each stage are left out on purpose so the
> challenge stays a challenge.

## 1. Scenario

Several web attacks were detected against one server and the only evidence
provided was its access log. The seven questions follow the attacker's own
order: what was used for reconnaissance, what came next, which attacks
followed, whether they worked, and whether anything was left behind.

No SIEM, no alert, no playbook. Just a text file.

## 2. Questions I Set Out to Answer

- Who is the source, and is it one actor or several?
- How many distinct stages are there, and where does each one begin and end?
- For each stage: tool or human, what was targeted, what did the server answer?
- Which stages succeeded, and what in the log proves it?
- Did the attacker change anything on the server before leaving?

## 3. Approach

A log this size is not meant to be read line by line. The attacker worked in
sequence and the log is written in time order, so the activity sits in the file
as consecutive blocks. The job was to find the block boundaries and then
describe each block.

Three signals mark a boundary. Any one of them can stay the same, but they do
not all stay the same when the activity changes:

| Signal | What a change means |
|---|---|
| User-Agent | A different tool is in use |
| Kind of path requested | The target changed (everything vs. one page) |
| Gap in timestamps | The attacker stopped to read results |

Method and tempo were used as secondary signals: GET vs POST, and dozens of
requests per second vs. one every few seconds.

## 4. How I Investigated

**Reading one line first.** Before searching anything I made sure I could split
a line into its fields: source IP, timestamp, method, path and parameters,
status, response size, referer, User-Agent. The log has no field labels, so
searching for the word "User-Agent" finds nothing; the value has to be searched.

**Stage one.** The first lines of the file carry a scanner's name in the
User-Agent. Searching for that name backwards from the end of the file gave the
last line of the stage, and therefore the first boundary.

**Stage two.** Directly below, three things change at once: a pause of almost a
minute, a new User-Agent claiming a browser nobody was using in the year of the
log, and paths that run in alphabetical order with nearly identical responses.
Alphabetical order is a wordlist, not a person. A handful of requests in this
block return a different status from the rest; those tell the attacker which
names exist even though access is refused.

**An interlude that is not an attack.** After a pause of several minutes the
traffic turns into a real browser session: each page is followed by its
stylesheet, scripts, images and fonts, and the referer field is filled in.
Tools request only their target; browsers fetch everything on the page. In this
part a protected page answers with a redirect to the login page, which is
normal behaviour, and a useful fact to keep for later.

**Stage three.** One hand-made request to a single page, a pause of about forty
seconds, then several requests per second to the same page. The User-Agent does
not change between the manual attempt and the automated ones, so tempo was the
only thing that exposed the tool. Every attempt returns the same status and the
same response size. I noted that pair as the failure signature and searched
downward for a request to the same page that returned something else.

To decide whether the stage succeeded I did not rely on the differing response
alone. I checked what the protected page from the interlude returned afterwards
and compared it with its earlier answer.

**Stage four.** After that point the requests are slow and deliberate. The
attacker first sends a harmless value to one parameter, which gives a baseline
response size, then starts sending payloads to the same parameter. I URL-decoded
the payloads by hand (`%20`, `%22`, `%27`) and looked at what exactly was being
injected: a bare operating system command, or a statement in the application's
programming language that in turn runs a command. That distinction decides the
name of the attack.

Success was judged by response size: each payload was compared with the
baseline and with the other payloads.

**Persistence.** The last lines of the file contain a payload that does not
read information but changes the system. I recorded it exactly as logged,
without decoding, because the encoded form is the evidence.

**Checking my own shortcut.** At one point I jumped ahead by searching for a
method name, on the assumption that the next stage would use it. That finds
what you expect and hides what you do not. Before recording the result I went
back and read every line between the previous boundary and the place the search
took me to, to confirm no other attack sat in between.

## 5. Limits of the Evidence

- **POST bodies are not logged.** The log shows that requests were sent to a
  form, not what was submitted.
- **Response content is not logged**, only its size. Size differences are
  strong hints, not proof of what was returned.
- **A logged request is not a confirmed result.** The log proves a
  system-changing command was sent. Whether it took effect has to be verified
  on the host itself, in its own event records.

A report on this incident should state these separately: what the log proves,
what it suggests, and what still needs to be checked on the server.

## 6. Lessons Learned

- Map the log instead of reading it: find the boundaries, then describe each
  block.
- Never trust a single signal. A tool can keep a browser's User-Agent; tempo,
  paths and timing still give it away.
- A status code has no fixed meaning. The same redirect is routine in one
  request and the decisive evidence in another. Read it against what the
  requester wanted.
- Note the "normal" response of a page before judging the abnormal ones.
- A keyword search is a hypothesis. Verify the lines it skipped.
- An editor's search is enough to find things; counting and unbiased overviews
  need the command line (`grep`, `awk`, `sort`, `uniq -c`). That is the skill I
  am practising next.
