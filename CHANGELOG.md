# Changelog

Newest first. **Update both servers** of a tunnel to the same release: the
two ends now check each other's version and the menu warns when they differ.

## 2.8.51

Self-Healing in two keys, and a review of the whole core with its bugs fixed.
Configs and the wire format are those of 2.8.50, and either end may be updated
first.

### Self-Healing in two keys (menu 7)
- **One switch** turns it on for every tunnel on the server, and for tunnels
  created later. **One button** tests every tunnel and corrects it at once.
- A line in plain words for each tunnel: no problem, what was corrected, or
  what is wrong and what would help.
- Everything that was on the page is under **Advanced**, unchanged.
- From the shell: `brokennode heal on`, `off`, `now`, `fix`.

### Fixed in the tunnels
- **kcp lost packets on a path that had lost none.** The end that listens took
  every link's packets into the system's default 208 KB buffer, whatever was
  configured, and dropped what a busy moment sent beyond it. It now has 8 MB
  (1 MB in gaming mode). In the lab, 16 users at full speed for 6 seconds:
  about 10,000 datagrams dropped before, none now, and about three times the
  speed. The same for wireguard with its disguise on.
- **tcp, ws and the other stream transports, reverse:** on a path that keeps
  cutting connections, the pause before connecting again grew to half a
  minute. It stays under about 5 seconds. In the lab, with every connection cut
  after 3 seconds: the longest time without a tunnel fell from 21 s to 7 s.
- **udp, icmp (and tcptun):** each DNS lookup or port scan over a UDP port held
  a socket for a minute; now 5 seconds, as on the other transports.
- **l2tp:** where the path carries less than 1454 bytes, the tunnel's packets
  went out in two pieces, which many networks drop. Its size is now lowered to
  what passes when the tunnel starts (a set `mtu` is kept). Update both ends
  soon after each other here: until then, on such a path, UDP packets of full
  size from the older end do not arrive.
- **Diagnose** took firewall rules about another device, a connection limit or
  a text filter for rules about your port, and said "open" or "BLOCKED"
  wrongly. It now reads the whole rule, and the chains other programs add.

### Fixed elsewhere
- **Full test (menu 9):** when the SSH connection to the foreign server was
  cut, every test after it failed with "no free ports", or the run stopped with
  "EOF". It now connects again, repeats the part that was cut, and says how
  often and when SSH was cut, which is a finding about the path by itself. If
  the server does not come back within 3 minutes it ends with a report.
- **Full test:** goes on when your own terminal is closed, and writes its
  report after every step instead of only at the end.
- Self-Healing blamed the tunnel for a line that loses packets: at 5% loss one
  time in five, at 3% more than half, with the advice to change the transport.
  It now names the tunnel only when the difference is certain (under 1% wrong)
  and otherwise says that more probes are needed.

## 2.8.50

Configs, tokens and the wire format of data are unchanged; 2.8.49 on the other
end keeps working. Update both servers all the same: some fixes sit on one end
only.

### New — Self-Healing Network (menu 7, `brokennode heal`)
- Watches each tunnel from inside its own process: ping, jitter and loss
  through the tunnel and outside it, links, retransmissions, and the server's
  CPU, memory and tables. Learns what is usual for this tunnel and says, with
  its evidence, what is wrong and what would help.
- Finds the largest packet that crosses the path, to the byte, and corrects the
  tunnel while it runs: no restart, users stay connected. Every change is
  checked for some minutes and undone if it does not help; it goes back up when
  the path does.
- Puts back this tunnel's own route, device or firewall rules when another
  program removes them.
- **Off until you turn it on**, per tunnel: monitor, recommendation, manual or
  safe auto, with daily limits, history, reports and an emergency stop. Never
  changes the transport, encryption, or anything of the server's own network.
- Works from one end alone. Downloads already open when the path starts to drop
  large packets go on by themselves only if it is on at both ends.

### Faster, with less CPU
- **udp, icmp, tcptun:** many packets per system call in both directions (TUN
  offload through wireguard-go's library, UDP GSO/GRO, sendmmsg). In the lab,
  against the previous build: udp 2.4 times the speed with 62% less CPU per
  GiB, icmp +40% and −29%, tcptun +32% and −26%. With the tunnel full, the
  slowest 1% of udp round trips fell from about 500 ms to 22 ms.
- **kcp:** UDP GSO/GRO as well: about 24% less CPU per GiB.
- What crosses the path is unchanged, so either end may be the older release;
  each server gains on its own. A kernel or network card without the feature
  goes on one packet at a time; `"offload": "off"` in the config forces that
  (it replaces `BN_NO_BATCH`).
- **A server short of memory** (under 256 MB and under a fifth free): the
  tunnel hands garbage back early. kcp used 43 MB instead of 97 MB there,
  for about 7% more CPU. Elsewhere nothing changes.

### Fixed — tunnels
- **A kernel tunnel (gre, gretap, ipip, sit, l2tp, wireguard) could be up and
  carry no user** on a server whose firewall ends in a REJECT/DROP: the
  tunnel's rules now go ahead of it. TCP's segment size is clamped to the
  tunnel's MTU, the path's MTU is searched for, and a missing iptables is
  said before the tunnel is saved.
- **kcp: every restart or update cut the users for 10 seconds or more.** An
  end that stops now says so and the other redials at once (measured: about
  2 s for the relay, 0.3 s for the foreign end).
- **icmp:** a relay with an icmp tunnel answers ordinary pings again. A
  foreign end no longer shows "up" (or blames the token) when the relay's
  tunnel is stopped and the relay's kernel answers in its place.
- **tcpnomux:** the regular sweep of idle carriers briefly made the tunnel
  look down and dial a second set of carriers.
- **udp/icmp:** lookups end as soon as they are answered, a service that is
  down takes one session instead of many, waiting sessions hold no buffer.
- **tcptun:** a new connection no longer waits on a write to the dead one.
- **Quota:** two writers could lose part of the counted traffic.
- **Ports kept from outgoing connections** are given back when a tunnel stops,
  fails or is killed; they stayed reserved, even after an uninstall.
- The other end's release is asked for before it is called "older than 2.8.6".

### Fixed — menu
- After each change on a tunnel's page the "press ENTER" prompt was invisible
  and the page looked frozen for up to two minutes.
- Enter on the direction page turned a direct tunnel into a reverse one; it
  now keeps the current value. A page left unchanged no longer restarts the
  tunnel.
- Changing the transport, direction or encryption prints the other end's code.
- Overwriting a tunnel, or an edit cut off halfway, never loses the working
  config. Ids and ports already in use are refused before saving.
- A tunnel that dies at every start is shown as FAILED with its reason. A
  kernel module this server lacks is named before the tunnel is created.
- A quota like "1.5TB" or "500GB" is read as such ("1tb" used to mean 1 GB and
  a word meant unlimited). Persian and Arabic digits work everywhere.
- Diagnose and Health check: also for the foreign end (its firewall, with the
  command that opens it); no false warnings for udp/icmp tunnels.

### Fixed — going back, testing
- Full test (menu 9): a gre/ipip/sit tunnel to another server no longer makes
  it skip that transport, and it says so when every tunnel in one direction
  fails while the other direction works.
- `BROKENNODE_REF=<commit>` with the installer really goes back to that
  release; before, the menu went back and the newer core stayed.
- Full test (menu 9) tries the users' path with ids of its own, and the speed
  test reports seconds in which nothing moved.

### فارسی
- **تازه: شبکهٔ خودترمیم (منوی ۷):** هر تانل را زیر نظر می‌گیرد، می‌گوید مشکل چیست و چرا، بزرگ‌ترین
  بستهٔ سالم مسیر را تا یک بایت پیدا می‌کند و بدون ری‌استارت اعمال می‌کند؛ اگر بهتر نشد خودش برمی‌گرداند.
  تا روشنش نکنید خاموش است و فقط روی یک سرور هم کار می‌کند.
- **سریع‌تر با CPU کمتر:** udp حدود ۲٫۴ برابر سرعت با ۶۲٪ CPU کمتر، icmp حدود ۴۰٪ سریع‌تر،
  tcptun حدود ۳۲٪ سریع‌تر و kcp حدود ۲۴٪ CPU کمتر (سنجش آزمایشگاهی). با نسخهٔ قبلی در طرف مقابل
  هم کار می‌کند. روی سرور کم‌رم، kcp حدود نصف حافظه می‌گیرد.
- **تانل‌های کرنلی (gre، l2tp، wireguard و …)** روی سروری که فایروالش آخر سر همه چیز
  را می‌بندد، «وصل» بودند ولی کاربر رد نمی‌شد. اصلاح شد. اندازهٔ بسته (MTU/MSS) هم خودکار
  تنظیم می‌شود و نبودن iptables قبل از ساخت گفته می‌شود.
- **kcp:** هر ری‌استارت یا آپدیت، کاربرها را بیشتر از ۱۰ ثانیه قطع می‌کرد؛ حالا حدود ۲ ثانیه.
- **icmp:** سرور ایران دوباره به پینگ معمولی جواب می‌دهد و وقتی تانل سمت مقابل خاموش است
  دیگر به اشتباه «وصل» نشان داده نمی‌شود.
- **منو:** صفحهٔ تانل بعد از هر تغییر یخ نمی‌زند؛ Enter جهت و رمزنگاری را عوض نمی‌کند؛ صفحهٔ
  بدون تغییر تانل را ری‌استارت نمی‌کند؛ کد سرور مقابل بعد از تغییر چاپ می‌شود.
- تانلی که هر بار موقع شروع می‌افتد با دلیلش FAILED نشان داده می‌شود؛ کانفیگ سالم گم نمی‌شود.
- سهمیه با TB و GB و عدد فارسی درست خوانده می‌شود.
- پورت‌های رزروشده بعد از توقف یا حذف تانل آزاد می‌شوند.
- برگشت به نسخهٔ قبلی با `BROKENNODE_REF` واقعاً انجام می‌شود.

## 2.8.49

### Fixed
- **A second l2tp tunnel on a server never started** while another l2tp
  tunnel ran there ("l2tp tunnel id N is already used on this server by the
  tunnel to <the other tunnel's server>"), even with different ids. Some
  iproute2 builds ignore the id in `ip l2tp show tunnel tunnel_id N` and list
  every tunnel; the core took the first one listed for the holder of its id.
  Only the tunnel with this tunnel's own id counts now. Running tunnels are
  not touched by the update beyond the usual restart.

### فارسی
- **تانل L2TP دوم روی یک سرور بالا نمی‌آمد** وقتی تانل L2TP دیگری روشن بود، حتی با
  شناسه‌های متفاوت. هسته تانل دیگر را صاحب شناسهٔ خودش حساب می‌کرد. اصلاح شد.

## 2.8.48

### Fixed
- **smux: a write that timed out could still send the caller's buffer
  later** (after Write returned, breaking the io.Writer contract; a reused
  buffer could put wrong bytes on the wire). A timed-out data frame that is
  still queued is now withdrawn; one already on the carrier is waited for
  and reported as written. The stream window no longer counts bytes that
  were never sent. Wire protocol unchanged; control frames unchanged.
- **UDP relay:** a slow first session open no longer loses the first
  answer (idle clock reset when the link is published); the tracked link
  keeps the small-buffer receive path; dropped datagrams (pending overflow,
  open failure, failed write, queue budget, stale) are now counted
  (`udp-dropped`).
- **MTCP:** picking a free link stops at the first idle link instead of
  scanning every link (same choice; up to 99.9% less time with many links).
- **Memory sizing honours the cgroup/container memory limit** instead of
  the host's total RAM.
- **Live stats (menu 8):** the terminal is restored on SIGHUP/SIGQUIT and
  when the terminal disappears; a re-read of the same snapshot (also the
  first two reads) no longer shows 0 rate; an unreadable value shows "unknown"; far less idle CPU.
- **Manager:** an interrupted config edit rolls back; a tuning page no
  longer breaks the menu that called it ("work: unbound variable"); a core
  binary not owned by root is not executed; a clear error when python3 is
  missing (update, apply, uninstall and start/stop/restart-all still work
  without it).
- **CI:** test steps that pipe output now fail on errors (pipefail); the
  e2e suite fails instead of silently skipping when it cannot run as root;
  the mixed-version test uses a pinned, checksummed old binary; reconnect,
  slow-reader, packet-soak and harsh-path tests now run in the soak job.
- Go toolchain 1.27.5 (four standard-library security fixes).

### فارسی
- smux: نوشتنی که timeout می‌خورد ممکن بود بعداً بافر برنامه را بفرستد؛ اصلاح شد.
- UDP: پاسخ اول بعد از باز شدن کند جلسه گم نمی‌شود؛ بسته‌های دورریخته شمرده می‌شوند.
- MTCP: انتخاب لینک آزاد بسیار سریع‌تر شد.
- محدودیت حافظهٔ cgroup/کانتینر رعایت می‌شود.
- آمار زنده (منو ۸): ترمینال در همهٔ حالت‌های خروج درست برمی‌گردد؛ مصرف CPU کمتر.
- منو: ویرایش نیمه‌کارهٔ کانفیگ برمی‌گردد؛ خطای «work: unbound variable» رفع شد.
- CI: تست‌هایی که شکست را پنهان می‌کردند اصلاح شدند.

## 2.8.47

### Fixed
- **Full test (menu 9) said "This core is older than the manager"** with
  the right core. The page checked the core with `lab -h`, which exits 2,
  and the manager's pipefail took that as "not supported". Only the
  manager changed; the tunnels are not restarted.
- **Full test, from the first field reports:**
  - udp and tcptun are no longer tried over IPv6 (they run over IPv4
    only; they showed as config errors).
  - The test now says what a failure means: a kernel tunnel that came up on
    both ends but passed nothing = the path drops that IP protocol (ipip 4,
    sit 41, gre 47); plain WireGuard failing where the disguised one works
    = WireGuard is filtered; sctp failing over IPv4 but working over IPv6;
    ws reset in one direction and fine in the other = a middlebox; mptcp
    with idle round trips far above tcp's.
  - "UDP receive buffer full" is no longer told to raise rmem_max when it
    is already high (the tests' own full-speed UDP did it).
  - A dropped burst of raw UDP is a warning, not a failure, when single
    packets pass (the path rate-limits unknown UDP; UDP tunnels worked).
  - "%!o(MISSING)" in the tunnel list header.

### فارسی
- **تست کامل (منو ۹) با core درست می‌گفت «core قدیمی است».** بررسی نسخه اشتباه بود؛
  فقط منو عوض شد و تانل‌ها ری‌استارت نمی‌شوند.
- **تست کامل، از گزارش‌های اول:** udp و tcptun دیگر روی IPv6 تست نمی‌شوند (فقط IPv4).
  حالا معنی هر خطا را می‌گوید: تانل کرنلی که دو طرف بالا آمد ولی چیزی رد نشد = مسیر آن
  پروتکل را می‌بندد (ipip، sit، gre)؛ WireGuard معمولی بسته ولی استتارشده باز؛ sctp روی
  IPv4 گیر می‌کند ولی روی IPv6 کار می‌کند؛ ws در یک جهت reset می‌شود؛ mptcp با تأخیر
  غیرعادی. توصیهٔ اشتباه rmem_max و خطای «%!o(MISSING)» هم رفع شد.

## 2.8.46

Follows 2.8.38. Builds numbered 2.8.39–2.8.45 that circulated were not
made from this source; to come back from one, run `BrokenNode.sh update`
on both servers (it installs this release over it).

### Added
- **Full test (menu 9, `BrokenNode lab`).** Run it on the Iran server: it
  asks for the foreign server's address, SSH port, user and password
  (Enter keeps the default; the password is kept in memory only), logs in
  and tests both servers (CPU steal, memory, disk, kernel modules, NIC
  queues and drops, firewall), the path between them (ping, path MTU,
  which ports and SNIs cross each way, raw speed, throttling) and every
  transport and option both ends can run, IPv4 and IPv6, both directions:
  speed, p50/p95/p99 ping, jitter, loss, CPU and memory, many users. Test
  tunnels use their own names, free ports and files in /tmp: **tunnels
  already running are not touched.** Packages are installed only if you
  say yes. Reports: `/root/brokennode-lab-*.txt` and `.json`.

### Fixed
- **sctp: connected, then a big transfer never finished.** SCTP has no MSS
  exchange and learns a smaller path only from ICMP, which many paths
  drop: small packets passed and every full-size one vanished (measured:
  stalled after 183 KB). Packets now fit a 1280-byte path, retransmit
  timers are 200 ms–10 s instead of 1–60 s, and Nagle is off. New option
  `sctp_maxseg` (0 = 1200, -1 = the kernel's choice). Note: Linux SCTP is
  Reno-only, about 1.4 Mbit/s at 80 ms and 0.5% loss where tcp gives
  120 — use tcp, mtcp or ws for downloads.
- **mptcp:** the log now says when the kernel cannot keep the carrier's
  unsent queue short (needs Linux 6.9+). Measured under load, mptcp's
  ping is still about 3× tcp's (the kernel queues inside its subflows,
  out of reach of the program): **for games use kcp or mtcp.**
- Security: golang.org/x/net 0.64.0 (GO-2026-7051).

### Upgrade / rollback
- Upgrade: `sudo BrokenNode update` on **both servers**.
- Rollback: before updating, keep the old core:
  `sudo cp /usr/local/bin/brokennode /root/brokennode.prev`. To go back:
  `sudo cp /root/brokennode.prev /usr/local/bin/brokennode` and restart the
  tunnels (menu → tunnel → restart), on both servers.

### فارسی
- **تست کامل (منو ۹، `BrokenNode lab`)** روی سرور ایران: آدرس سرور خارج، پورت SSH،
  کاربر و رمز را می‌پرسد (Enter = پیش‌فرض؛ رمز فقط در حافظه می‌ماند) و هر دو سرور،
  مسیر بینشان (پینگ، MTU، پورت‌ها و SNIهای باز در هر جهت، سرعت خام، محدودیت سرعت) و همهٔ
  ترنسپورت‌ها و تنظیمات را روی IPv4 و IPv6 در هر دو جهت تست می‌کند: سرعت، پینگ
  p50/p95/p99، jitter، loss، CPU و رم. تانل‌های فعال دست نمی‌خورند؛ پکیج فقط با اجازهٔ
  شما نصب می‌شود. گزارش در `/root/brokennode-lab-*`.
- **sctp:** وصل می‌شد ولی انتقال حجیم گیر می‌کرد (بسته‌های بزرگ در مسیرهایی که ICMP را
  می‌بندند گم می‌شدند). حالا بسته‌ها در مسیر ۱۲۸۰ بایتی جا می‌شوند و زمان‌سنج‌ها کوتاه‌ترند.
  SCTP لینوکس ذاتاً کند است (~۱.۴ مگابیت در برابر ~۱۲۰ مگابیت tcp)؛ برای دانلود
  tcp/mtcp/ws.
- **mptcp:** زیر بار پینگش حدود ۳ برابر tcp است (صف داخل کرنل)؛ برای بازی kcp یا mtcp.
- نسخه‌های ۲.۸.۳۹ تا ۲.۸.۴۵ از این سورس ساخته نشده‌اند؛ با `BrokenNode update` روی هر
  دو سرور این نسخه جایگزینشان می‌شود.

## 2.8.38

### Added
- **WireGuard disguise (`wg_obfs`).** Plain WireGuard is easy to recognise
  and is blocked on many paths, often IPv4 in Iran, so it only worked over
  IPv6, whose route can be longer (a higher ping than kcp on IPv4). With
  the disguise on, a small relay in the tunnel's process rewrites each
  packet so no fixed byte or handshake size is left; the kernel still
  encrypts. Cost: 5 bytes a packet and about 0.04 ms a round trip. It is
  asked when a WireGuard tunnel is made (Enter = on), can be switched in
  tunnel → 11) Tune, and is carried by the share code: **both ends must
  match.** Health check suggests it when WireGuard gets no handshake.

### فارسی
- **استتار WireGuard (`wg_obfs`).** WireGuard معمولی به‌راحتی شناخته و در خیلی از
  مسیرها (اغلب IPv4 در ایران) بسته می‌شود، پس فقط روی IPv6 کار می‌کرد که مسیرش ممکن است
  طولانی‌تر باشد (پینگ بالاتر از kcp روی IPv4). با روشن کردن استتار، یک رله کوچک داخل
  پروسس تانل هر بسته را طوری تغییر می‌دهد که هیچ بایت یا اندازهٔ ثابتی نماند؛ رمزنگاری
  همچنان در کرنل است. هزینه: ۵ بایت در هر بسته و حدود ۰٫۰۴ میلی‌ثانیه. موقع ساخت تانل
  WireGuard پرسیده می‌شود (Enter = روشن)، از تانل ← ۱۱) Tune عوض می‌شود و share code آن را
  منتقل می‌کند: **هر دو طرف باید یکسان باشند.**

## 2.8.37

### Removed
- **The page icons** (2.8.36): the menu is back to plain text.

### فارسی
- **آیکون‌های صفحه‌ها** (2.8.36) حذف شدند؛ منو دوباره فقط متن است.

## 2.8.36

### Fixed
- **Live stats (tunnel → 8) filled the server's CPU.** The page started a
  process for every number and every open file of the tunnel, every second:
  with 3000 open sockets that was 736 processes a second and 89% of a core,
  just to watch. The page now lives in the core (`brokennode stats`): one
  process that reads the numbers directly, about 0.6% of a core and no new
  processes. Ctrl+C leaves the page, not the manager.
- **A download could end early after the user closed its upload half**
  (the multiplexed stream transports: `tcp`, `mtcp`, `mptcp`, `ws`, `kcp`
  and the rest except `tcpnomux`). When the
  user's side finished sending and the reply was still arriving, a race in
  the stream library could end the reply short with a clean close (seen in
  testing: 3.7 of 4 MiB). The rest of the reply is now always delivered
  first.

### Removed
- **The link between the two servers (node sync) and its API.** Each server
  runs its tunnels on its own, as before 2.8.24. The update stops and deletes
  the `brokennode-sync` service and its stored state on its own; tunnels are
  not touched. With it go the other end's lines on the tunnel page, the
  both-servers logs, the raw-path speed measurement and the API (main menu 7
  and 8 stay unused). **Logs** (→ 4) shows this server's log: live, recent,
  or problems only.

### Changed
- **Simpler pages.** Live stats is one screen: speed with a two-minute chart,
  users and connections, ping, traffic, the server's CPU, RAM and load, the
  tunnel's CPU and memory, the network card. The tunnel card drops repeated
  lines (the release only shows when the two ends differ), and the tunnel
  menu is shorter.
- **Icons.** Every page shows its pixel-art icon beside the title (the
  tunnel page shows the tunnel's state: connected, connecting, stopped or
  error). Off when the terminal is under 72x34 or not a terminal;
  `BN_ICONS=0` turns them off.
- Includes 2.8.35 (UDP sessions take bursts).

### فارسی
- **آمار زنده (تانل ← ۸) CPU سرور را پر می‌کرد.** صفحه هر ثانیه برای هر عدد و هر فایل
  باز تانل یک پروسس اجرا می‌کرد: با ۳۰۰۰ سوکت باز، ۷۳۶ پروسس در ثانیه و ۸۹٪ یک هسته،
  فقط برای تماشا. حالا صفحه داخل هسته است (`brokennode stats`): یک پروسس که اعداد را
  مستقیم می‌خواند، حدود ۰٫۶٪ یک هسته و بدون پروسس جدید. Ctrl+C فقط از صفحه خارج می‌شود.
- **دانلود ممکن بود بعد از اینکه کاربر ارسالش را بست زودتر تمام شود** (ترنسپورت‌های
  stream با multiplex، مثل `tcp`، `mtcp`، `mptcp`، `ws`، `kcp`؛ به‌جز `tcpnomux`). یک race در کتابخانهٔ stream پاسخ را کوتاه
  و بدون خطا می‌بست (در تست: ۳٫۷ از ۴ مگابایت). حالا همیشه باقی پاسخ اول تحویل می‌شود.
- **اتصال بین دو سرور (node) و API آن حذف شد.** هر سرور مثل قبل از 2.8.24 تانل‌هایش را
  خودش اجرا می‌کند. بروزرسانی سرویس `brokennode-sync` و داده‌هایش را خودکار پاک می‌کند؛
  به تانل‌ها دست نمی‌زند. **لاگ‌ها** (← ۴) لاگ همین سرور است: زنده، اخیر، یا فقط خطاها.
- **صفحه‌های خلوت‌تر.** آمار زنده یک صفحهٔ ساده است؛ کارت تانل خطوط تکراری ندارد (نسخه
  فقط وقتی دو طرف فرق دارند نشان داده می‌شود)؛ منوی تانل کوتاه‌تر شد.
- **آیکون‌ها.** هر صفحه آیکون پیکسلی خودش را کنار عنوان دارد (صفحهٔ تانل وضعیت تانل را
  نشان می‌دهد: وصل، در حال اتصال، متوقف، خطا). در ترمینال کوچک‌تر از 72x34 نمایش داده
  نمی‌شوند؛ با `BN_ICONS=0` خاموش می‌شوند.
- شامل 2.8.35 (UDP در لحظه‌های شلوغ).

## 2.8.35

### Fixed
- **Bursts of UDP replies (games, calls) could be dropped on the Iran
  server.** Each user's UDP session had a 1 MB receive buffer; a burst of
  replies while the server was busy overflowed it (measured: 158 of 4000
  datagrams lost). It is now 4 MB, a limit rather than memory in use: it is
  taken only while datagrams wait.

### فارسی
- **انفجار پاسخ‌های UDP (بازی، تماس) ممکن بود روی سرور ایران دور ریخته شود.**
  بافر هر نشست UDP یک مگابایت بود و در لحظه‌های شلوغ پر می‌شد (اندازه‌گیری: ۱۵۸ از
  ۴۰۰۰ بسته). حالا ۴ مگابایت است؛ این سقف است، نه حافظهٔ مصرفی.

## 2.8.34

### Changed
- **17) tcptun is no longer in the transport list.** It is the same tunnel
  as **10) gre → 3) inside TCP**, which is where it is made now. Existing
  tcptun tunnels and share codes work as before, and 17 typed by habit
  still makes it (the number stays taken).

### فارسی
- **گزینهٔ ۱۷ (tcptun) از فهرست ترنسپورت‌ها حذف شد.** همان تانل از مسیر
  **۱۰) gre ← ۳) داخل TCP** ساخته می‌شود. تانل‌ها و share codeهای قبلی tcptun مثل قبل
  کار می‌کنند.

## 2.8.33

### Added
- **WireGuard (`wireguard`, menu 18): an encrypted kernel tunnel for games
  and calls.** The kernel's own WireGuard between the two servers, over UDP:
  encrypted and authenticated in the kernel with no userspace hop, so the
  lowest latency of the encrypted transports. Nothing extra to set up: both
  ends derive their keys from the tunnel's token (it never crosses), and each
  listens on one UDP port (the same on both, default 51820) and keeps the
  session warm, so either end brings it back after a restart. Users' ports,
  the speed test, live stats and the link between the two servers work as
  on gre. Doctor shows the last handshake (none: the other end is down, the
  tokens differ, or the UDP port is blocked). Needs Linux 5.6+ (the
  `wireguard` module) on both servers; the `wg` tool is not needed. Its
  handshake is easy for a filter to recognise: where it is blocked, use gre
  inside UDP or udp.

### Fixed
- **sctp: a connection could fail for nothing and leave a dead one behind.**
  The connect was interrupted by the Go runtime's own signal, the kernel
  restarted it and found it already connected, and the library called that
  a failure and closed it. It now dials again.

### فارسی
- **WireGuard (`wireguard`، منوی ۱۸): تانل کرنلی رمزنگاری‌شده برای بازی و تماس.**
  WireGuard خود کرنل بین دو سرور روی UDP: رمزنگاری داخل کرنل و بدون برنامهٔ واسط،
  یعنی کمترین تأخیر بین ترنسپورت‌های رمزدار. تنظیم اضافه ندارد: کلیدهای هر دو سر
  از توکن تانل ساخته می‌شوند و فقط یک پورت UDP (هر دو سر یکی، پیش‌فرض 51820) لازم است.
  روی هر دو سرور لینوکس ۵.۶ به بالا لازم است. دست‌دادن WireGuard برای فیلتر قابل
  تشخیص است؛ جایی که بسته باشد از gre داخل UDP یا udp استفاده کنید.
- **sctp:** اتصال‌هایی که بی‌دلیل خطا می‌دادند رفع شد.

## 2.8.32

### Changed
- **The two servers of a tunnel talk through the tunnel itself.** Their
  shared logs, state, diagnosis and recovery no longer use a port of their
  own: nothing listens on TCP 9443 any more, on either server, and there is
  nothing to open in a firewall. The Iran server opens the link through the
  tunnel (a stream of the tunnel for tcp, mtcp, ws, kcp, tcpnomux…; the
  foreign end's tunnel address for gre, ipip, udp, icmp, tcptun…). With
  several tunnels between the same two servers each one carries the link,
  so the other server stays in view while any of them works. **Update both servers**: with one end older the
  tunnel works as before, only the other end's logs and state do not show.
- **The API sends instead of listening.** One setting: your bot's or site's
  URL (menu 8). The Iran server sends every event as it happens and the
  whole state every 10 seconds (every tunnel's users, connections, ping,
  loss, speed, traffic this run and over every run, the last 60 minutes, the
  other end's state; this server's CPU, load and memory), each request
  signed. No port is opened, no key to keep, nothing can be asked or changed
  through it; no token, password or IP address is in it. The API key and the
  read routes of 2.8.31 are gone.
- The path speed test (15) opens a TCP port only while it runs (9443 if it
  is free) and closes it right after.

### Fixed
- **"health check failed: packet loss 20%" every hour or so on a good
  path.** The check sent 5 pings, so one lost ping was 20%: enough to warn.
  It now sends 10, and warns only when two checks in a row see the loss.
- **"its IP may have changed" on an IPv6 server whose IP had not.** An IPv6
  address was cut at its last colon (2a0d:…::2 read as 2a0d:…:) and
  compared with the config. The check is gone with the old port it came from.
- **"the two ends disagree: core release differs" again after every restart
  of the sync service** (the API menu restarted it on each change). A
  difference is said once, and the menu no longer restarts anything.
- **An sctp relay could crash** when a foreign end's connection was gone
  by the time it was accepted (a dial retried at once): the library returned
  no address for it, and printing that took the relay down. It is now
  named "peer-gone" and the connection is dropped like any failed one.

### فارسی
- **دو سرور یک تانل از داخل خود تانل با هم حرف می‌زنند.** لاگ مشترک، وضعیت،
  عیب‌یابی و بازیابی دیگر پورت جداگانه ندارند: روی هیچ‌کدام از دو سرور چیزی روی
  TCP 9443 گوش نمی‌دهد و چیزی برای باز کردن در فایروال نیست. اگر چند تانل بین همان
  دو سرور باشد، همه ارتباط را می‌برند و تا وقتی یکی کار کند سرور دیگر دیده می‌شود. **هر دو
  سرور را به‌روز کنید**؛ اگر یک سر قدیمی بماند تانل مثل قبل کار می‌کند و فقط لاگ و
  وضعیت سر دیگر نمی‌آید.
- **API به‌جای گوش دادن، می‌فرستد.** فقط یک تنظیم: آدرس ربات یا سایت (منوی ۸).
  سرور ایران هر رویداد را همان لحظه و کل وضعیت را هر ۱۰ ثانیه، امضاشده، می‌فرستد.
  هیچ پورتی باز نمی‌شود، کلیدی برای نگه داشتن نیست و از طریق آن نمی‌شود چیزی پرسید
  یا تغییر داد.
- **هشدار «packet loss 20%» روی مسیر سالم** رفع شد: با ۵ پینگ، یک پینگ گم‌شده ۲۰٪
  حساب می‌شد. حالا ۱۰ پینگ و فقط اگر دو بررسی پشت‌سرهم گم‌شدن ببینند.
- **هشدار اشتباه «its IP may have changed» روی سرور IPv6** رفع شد.
- **تکرار «core release differs» بعد از هر ری‌استارت** رفع شد.

## 2.8.31

### Added
- **A read-only API for a Telegram bot or a website (menu 8, `brokennode
  sync api`).** On the Iran server only, off until you turn it on. It reads
  every tunnel (state, links, ping, users, connections, speed, this run's
  and lifetime traffic, 24 h of per-minute history, the other end's state),
  this server (load, memory, uptime) and both servers' events. Nothing can
  be changed through it: only GET, and no route that writes. A random key,
  shown once and kept only as a hash; wrong keys are held off; HTTPS when it
  listens beyond 127.0.0.1. It does not start on a server that is the
  foreign end of a tunnel, and stops answering if such a tunnel is added.
- **Callbacks:** each event is POSTed as it happens to the URLs you add,
  signed (HMAC-SHA256) so the receiver can check it came from your server.
  Sent from a queue in the background: a slow URL never touches a tunnel.
  See "Read-only API" in the README.

## 2.8.30

### Changed
- **udp and icmp tunnels: less CPU, more speed.** The packets that arrive
  from the other server are now taken several at a time (one `recvmmsg`
  system call for all those waiting) instead of one call each. Measured
  against 2.8.29 on the same machine: CPU per GiB −7% (udp) and −10%
  (icmp), one connection's speed +6% and +10%, the same latency and no more
  packet loss. Nothing changes on the wire: either server may still run an
  older release. Every other transport is untouched. If it ever misbehaves,
  `BN_NO_BATCH=1` in the tunnel's environment restores the old way.

## 2.8.29

### Fixed
- **A gre (or ipip, sit) tunnel inside UDP was listed as "gre · proxy".**
  It has no proxy: the menu reads a tunnel's details as tab-separated
  fields, and an empty one (no proxy) let the next one ("in UDP") take its
  place. The list, the tunnel's card and its page now say "gre · in UDP".
  Nothing in the tunnel's settings was wrong, and nothing changes in how it
  runs.

## 2.8.28

### Changed
- **Speed test (15) is thorough, asks nothing, and measures the path too.**
  1. The path between the two servers, outside the tunnel: ping and loss,
     and its raw speed (download and upload, one connection and eight),
     over the servers' own link (TCP 9443).
  2. The tunnel, with its own transport only: ping, spread and jitter, one
     user's speed (one connection) and all users' (eight), each direction.
  Every second's speed is kept, so the result says how steady it was, and
  whether a swing (900, then 500) comes from the path itself — the route
  between the servers — or from the tunnel. The table puts the path and the
  tunnel side by side, with the share of the path the tunnel delivers. The
  UDP question is gone.
- **Logs (4) holds everything about both servers:** what each end says now
  (at the top), this server's log live, both servers' logs live in time
  order, their history, problems only, and the diagnosis from both ends.
  The separate "Both servers" section (20–23) is gone.
- **Live stats (8) shows the charts and the exact numbers together**:
  charts above (the traffic now, the last 24 hours, CPU — as many as the
  window holds), the numbers below. `c` switches to charts only, numbers
  only, and back.

### Fixed
- The speed test's summary showed the UDP figures as the TCP result, with
  an empty ping, when the UDP test had run, and so a negative "the tunnel
  adds -76ms" and a wrong line in the history.

## 2.8.27

### Changed
- **Both servers is back on every tunnel's page, with nothing to set up.**
  20 logs of both servers, 21 both ends now, 22 diagnose from both ends,
  23 recovery history, and the tunnel's card shows the other end. There is
  no pairing and no "Link the two servers" any more: each tunnel's token
  links its two servers by itself. The foreign server connects to the Iran
  server on TCP 9443; the key that signs every message and the Iran
  server's certificate both come from the token, which never leaves either
  server. Update **both** servers; the Iran server's TCP 9443 must accept
  the foreign server (most servers have no firewall in the way).

### Fixed
- **Traffic totals and other numbers no longer start again from zero after a
  restart or an update.** A gre (or other kernel or packet) tunnel counts on
  its network device, whose counters start over with every run, and those
  never reached the saved totals; the foreign server saved none at all. Now
  every tunnel, on both servers, keeps: the bytes up and down over every
  run, the most connections at once, the connections opened, the number of
  runs and since when — shown on the tunnel's card, on the main screen and
  in Live stats.
- **Live stats charts the last 24 hours** (download and upload a bar for a
  few minutes), kept across restarts and updates.

## 2.8.26

### Added
- **Live charts in Live stats (8).** The page now opens on graphs of the
  last minutes, one value a second: the tunnel's download and upload, its
  connections and links, the server's CPU, the tunnel's own CPU, RAM (and
  swap), the load, the network card's receive and send, and the disk's
  reads and writes, each with its current value, peak and average, and a
  hardware line (CPU model and clock, cores, RAM, disk space, temperature
  where the server reports one, uptime). Two charts a row on a wide window,
  one on a narrow one; the charts grow with the window. Press **c** to
  switch to the exact numbers and back; any other key returns.

### Removed
- **Node Sync is gone,** with "Both servers" (20-24) on the tunnel page and
  `BrokenNode sync` / `sync-join`. Updating stops and removes its service
  (`brokennode-sync`) and its stored logs; the tunnels are not touched.
  Recovery stays with each server's own health check, which never depended
  on the link between the two.

### Fixed
- **A tunnel moved to gre (or ipip, udp, icmp, tcptun) kept its proxy
  setting.** The proxy only runs on the stream transports, so it never
  worked there, the list still said "proxy" — and the core refuses such a
  config at start, so the tunnel would not have come back after its next
  restart (an update, a reboot, a recovery). Changing the transport now
  removes the proxy and says so, the list and the tunnel's page no longer
  show "proxy" on these transports, and opening the menu repairs a config
  left that way by an older release.

## 2.8.25

### Fixed
- **mtcp: sudden disconnects.** When two foreign servers (or an old copy of
  the core left running on one) connected to the same tunnel, every new link
  of one made the relay close every link of the other: both saw "connection
  reset by peer" and reconnected, for ever — measured, 14 drops in 20 seconds
  on one end. The relay now closes another run's links only when they come
  from the same server (a restart), keeps both servers' links otherwise, and
  says that two foreign servers share the tunnel.

### Changed
- **Node Sync is no longer a section of the main menu.** What matters of it
  is on every tunnel's page, under "Both servers":
  20 logs of both servers (this tunnel, in time order, or live),
  21 both ends now, 22 diagnose from both ends, 23 recovery history,
  24 link the two servers (pairing, on/off, settings). The tunnel's card
  shows what the other end says about it. Nothing changes for servers that
  are not linked; `BrokenNode sync-join <code>` still works.
- **Live stats (8) shows everything, exactly:** the tunnel's traffic
  (bytes per second and Mbit/s over the exact interval the core measured, to
  the millisecond; exact byte totals), connections, links and ping, its
  device's bytes and packets, its process (CPU of one core and of all,
  memory, threads, open files and sockets), and the server (CPU by kind,
  load, RAM, the network card's bytes, packets, drops and errors, sockets,
  conntrack).

## 2.8.24

### New
- **Node Sync (main menu → 7).** The servers at the two ends of your tunnels
  now talk to each other — over a connection of their own, never a tunnel's,
  so it works the same with every transport and stopping it changes nothing
  for users. Off until you turn it on.
  - **Shared logs:** what happens on one server shows on the other, marked
    with the server it came from: tunnels started, stopped, connected,
    disconnected, reconnected, handshake failures, health, traffic (started,
    idle, RX/TX totals), recoveries, settings changed. Nothing is lost while
    the servers cannot reach each other: it follows when they can again, once,
    without duplicates. Views: combined, local, remote, errors, recovery,
    traffic, the link itself, and live.
  - **Each tunnel's three states, on both ends:** connected, healthy, and
    traffic — a tunnel nobody uses is "idle", never "disconnected".
  - **Diagnosis from both ends:** when a tunnel breaks, each server checks its
    side (the same checks as Diagnose) and the two are compared: the other end
    stopped, no tunnel with this token there, a different release, transport,
    encryption, port or tunnel addresses that differ, the other server's IP
    changed, the path dropping the tunnel's protocol and port, handshake
    failures, packet loss.
  - **Safe recovery:** a tunnel that should run and does not is restarted,
    at most 5 times in 2 hours with growing pauses, and only after asking the
    other server (when its end is the one down, that server is asked to
    restart its own). Then it waits for you. Routing, firewall, addresses,
    MTU, tokens and encryption are never changed by it.
  - **Settings both ends should share** are compared, and a difference is
    reported — never changed on its own.
  - Secure: TLS with the other server's certificate pinned, every request
    signed with the pair's own key, replays refused, a pairing code that
    works once for an hour, peers you can revoke. No token or code ever goes
    into the shared log or across.
- To pair: on the server that takes connections (usually Iran) Node Sync →
  10 to enable it, then 2 → 1 for a code; on the other server Node Sync → 2 →
  2 and paste it (or `BrokenNode sync-join <code>`). Allow the sync port
  (default TCP 9443) for the other server's IP in that server's firewall.

## 2.8.23

### Fixed
- **gre and the other kernel tunnels: the foreign end showed DOWN** although
  the tunnel worked, and the main menu warned about it. Kernel tunnels have
  no link count; one was set at 0 by mistake.
- **Connections counted wrong on kernel tunnels.** The kernel keeps a
  connection in its table for hours after it died without closing (after an
  outage, hundreds); they were counted as users' connections. Now a
  connection counts when it carried something in the last 3 minutes, and the
  page says how many idle or dead ones the kernel still holds.
- **Kernel tunnels showed 0 users and connections on Ubuntu** (and on a
  busy server). The kernel's connection table was read from a file Ubuntu's
  kernels do not have; it is now read the way the conntrack tool reads it
  (netlink), on every distribution, in the background and less often the
  larger it is. The page says why when it cannot count.
- **Packet tunnels (udp, icmp, tcptun): the relay showed 0 users.** Their
  relay counts its users itself again.
- **Security updates:** three libraries the core uses had published
  vulnerabilities (websocket, compression); updated, and the release is built
  with Go 1.27.4 (a fix in its HTTP code).
- The all-time traffic of kernel and packet tunnels showed 0 B; it is no
  longer shown for them. The foreign end of a kernel tunnel no longer says
  the other end's release is "not known yet" (kernel tunnels do not exchange
  it), and its ports read "set on the relay".

## 2.8.22

### New
- **A new menu.** The main menu opens on a summary of every tunnel on the
  server: how many run, are down or stopped, users and connections online,
  traffic, and whether the other servers run the same release. A tunnel that
  is down is named at the bottom, with where to look. Options are grouped
  (tunnels, tools, system); the numbers are the same as before.
- **Manage tunnels is a table:** state and for how long (up 6d, DOWN 4m),
  transport, users, connections (tcp/udp), traffic and ping, with the reason
  under a tunnel that is not well.
- **Each tunnel has its own page:** peer, release check, links and their ping
  (lowest, average, highest), users, connections by protocol and by port,
  ports served, speed now, traffic this run and all time, how long it has
  run. Its options are grouped (run, watch & test, change, config & share)
  and show their current value; the numbers are the same as before.
- **Users and connections for every transport.** The core now reports the
  number of users (distinct addresses), open connections per port and
  protocol, and the links' round-trip time (from TCP and kcp themselves,
  nothing extra is sent). Kernel tunnels (gre, ipip, ...) and packet tunnels
  (udp, icmp, tcptun) count their users from the kernel's connection table.
- **Live stats and the Health check show all of it**; the Health check ends
  with a count of OK, warnings and problems, and lists every core running on
  the server with its real version.

### Fixed
- **tcpnomux used a lot of memory and sockets with many users.** Every UDP
  flow — each DNS lookup, from a new port each time — held a carrier and a
  socket on the foreign server for a full minute. A flow that got at most one
  answer now goes after 5 seconds; a real conversation (a game, a call, QUIC)
  keeps the minute. UDP sessions also start with small buffers. Measured at
  200 lookups a second: 1266 sessions instead of about 12000, and 165 MB on
  the foreign server instead of 455 MB. This helps UDP on every transport.
- **"The other server runs 2.8.9" while both run the new release.** An old
  copy of the core was still running (a tunnel not restarted after an
  interrupted update, or started by hand). The log now names the address the
  old release came from; opening the menu restarts a tunnel still on an older
  core, and names a core that no tunnel started.
- **An update started tunnels that had been stopped on purpose.** Now only
  the tunnels meant to run are restarted onto the new core.
- An update left a file in /tmp each time; a failed update now returns to
  the menu.
- The Health check said a port was not listening on a busy server although
  it was; a tunnel stopped on purpose is no longer counted as a problem.
- Columns lined up wrong on servers whose language setting is "C".

## 2.8.21

### Fixed
- **A cleanup in another network namespace could undo a live tunnel's GRO
  setting.** The marks BrokenNode keeps in /run are shared by every network
  namespace on a server (containers, tests); a cleanup run in one of them saw
  none of the host's tunnels and removed their marks, turning GRO back on
  under a running tunnel inside UDP. Marks now name their namespace.
- "The other server hung up at the handshake" now says to check the token
  too: with aead a different token looks exactly like that.
- **Upgrading from 2.8.20 or older, the old marks are now safe too.** A
  cleanup in another namespace still treated the old, unnamed marks as its
  own, so a tunnel started before the upgrade could be left with GRO off
  after it stopped. Unnamed marks now belong to the server's own namespace only.
- **Memory after a burst of users now goes back down on Debian.** Debian turns
  transparent huge pages on for every program. The kernel then put the memory
  the core had freed after a burst back into huge pages: after 5000 users the
  foreign end kept 200 MB while idle, and still grew. The core now turns huge
  pages off for itself: after 3000 users both ends now settle at about 23 MB
  (the same test without the change kept 100-130 MB, all in huge pages).
- **mtcp: a few users failed right after a short outage.** After the path
  dropped for a few seconds, some links still waited out TCP's retransmit
  timer. A user put on one of them was cut off a second later, when the
  other server gave that link up. The relay now checks the link's socket and
  uses another link while one is still retrying. In the 5-second outage test
  this dropped 1-6 of 20 users before; now none.

### Improved
- **doctor finds a path that drops full-size packets.** If the path between
  the servers carries less than the tunnel's MTU and filters the ICMP that
  would say so, small packets get through but transfers stall, and the
  tunnel looks connected. doctor now also sends full-size pings through
  udp, icmp, tcptun and kernel tunnels. When those fail it says so and
  suggests a lower `mtu` (menu → this tunnel → tune). For kcp, set
  `kcp_mtu` to 1200 on such paths.

---

## فارسی — 2.8.21

### رفع اشکال
- **پاک‌سازی در یک network namespace دیگر می‌توانست تنظیم GRO یک تانل روشن را برگرداند.** نشانه‌هایی که
  BrokenNode در /run نگه می‌دارد بین همهٔ namespaceهای یک سرور (کانتینرها، تست‌ها) مشترک است؛ پاک‌سازی در یکی
  از آن‌ها هیچ‌کدام از تانل‌های سرور را نمی‌دید و نشانه‌هایشان را پاک می‌کرد و GRO را زیر یک تانل روشنِ داخل UDP
  دوباره روشن می‌کرد. حالا هر نشانه namespace خودش را دارد.
- پیام «the other server hung up at the handshake» حالا می‌گوید توکن را هم بررسی کنید: با aead توکن متفاوت دقیقاً
  همین‌طور دیده می‌شود.
- **هنگام ارتقا از ۲.۸.۲۰ یا قدیمی‌تر، نشانه‌های قدیمی هم امن‌اند.** پاک‌سازی در یک namespace دیگر هنوز نشانه‌های
  قدیمیِ بی‌نام را مال خودش می‌دانست، پس تانلی که پیش از ارتقا روشن شده بود ممکن بود بعد از خاموش شدن GRO را خاموش
  باقی بگذارد. حالا نشانه‌های بی‌نام فقط مال namespace خود سرور هستند.
- **حافظه بعد از هجوم کاربران حالا روی دبیان پایین می‌آید.** دبیان transparent huge pages را برای همهٔ برنامه‌ها
  روشن می‌کند و کرنل حافظه‌ای را که هسته بعد از هجوم آزاد کرده بود دوباره به صفحه‌های بزرگ تبدیل می‌کرد: بعد از ۵۰۰۰
  کاربر سمت خارج در حالت بیکار ۲۰۰ مگابایت نگه می‌داشت و باز هم بالا می‌رفت. حالا هسته صفحه‌های بزرگ را برای خودش
  خاموش می‌کند: بعد از ۳۰۰۰ کاربر هر دو سر حدود ۲۳ مگابایت می‌مانند (همان تست بدون این تغییر ۱۰۰ تا ۱۳۰ مگابایت
  نگه می‌داشت، همه در صفحه‌های بزرگ).
- **mtcp: چند کاربر درست بعد از یک قطعی کوتاه قطع می‌شدند.** بعد از چند ثانیه قطعی مسیر، بعضی لینک‌ها هنوز منتظر
  تایمر ارسال دوبارهٔ TCP بودند و کاربری که روی یکی از آن‌ها می‌افتاد یک ثانیه بعد، وقتی سرور دیگر آن لینک را رها می‌کرد،
  قطع می‌شد. حالا سرور ایران وضعیت سوکت لینک را نگاه می‌کند و تا وقتی لینکی در حال تلاش دوباره است از لینک دیگری
  استفاده می‌کند. در تست قطعی ۵ ثانیه‌ای قبلاً ۱ تا ۶ کاربر از ۲۰ کاربر قطع می‌شدند؛ حالا هیچ‌کدام.

### بهبود
- **doctor مسیری را که بسته‌های کامل را دور می‌اندازد پیدا می‌کند.** اگر مسیر بین دو سرور کمتر از MTU تانل را
  عبور دهد و ICMPی را که این را خبر می‌دهد فیلتر کند، بسته‌های کوچک رد می‌شوند ولی انتقال‌ها گیر می‌کنند و تانل وصل
  به نظر می‌رسد. حالا doctor برای تانل‌های udp و icmp و tcptun و تانل‌های کرنلی پینگ با اندازهٔ کامل هم می‌فرستد و
  اگر رد نشود همین را می‌گوید و `mtu` کمتر را پیشنهاد می‌کند (منو ← این تانل ← tune). برای kcp روی چنین مسیرهایی
  `kcp_mtu` را ۱۲۰۰ بگذارید.

---

## 2.8.20

### Fixed
- **mtcp: one user was held to about 80-90 Mbit/s** on an 80 ms path, and UDP
  through mtcp lost over half its packets at 100 Mbit/s. The per-user window
  set in 2.8.11 (1 MB on a 2 GB server) was too small for the path's delay.
  It is now RAM/512 between 2 and 8 MB: measured on a real Iran-Germany pair,
  one user 212-241 Mbit/s (was 77-94), the speed test 535-580/833-851 (was
  335/334), UDP loss about 1% (was 59%), for a little more memory with many
  slow users (60 of them: 115 MB instead of 48 on a 2 GB box at most).
- **GRE inside UDP after a crash took two tries to come back** on newer
  kernels (7.0): the UDP port the killed run left open was taken for another
  program's. It is reused at once now.
- **`BrokenNode update` with no terminal left the old core running** (over
  `ssh server BrokenNode update`, or from a script): it downloaded and checked
  the release and said "Installed", but the new core is applied by the menu,
  which does not open without a terminal. It is applied now (`BrokenNode
  apply` does the same by hand).
- **The UDP speed test could report 0 Mbit/s** when the first 2 seconds lost
  a few packets (a new flow being set up): it tries the lowest rate again, and
  a path that loses at every rate is shown with its real loss.

---

## فارسی — 2.8.20

### رفع اشکال
- **mtcp: هر کاربر روی مسیر ۸۰ میلی‌ثانیه‌ای به حدود ۸۰ تا ۹۰ مگابیت محدود بود** و UDP داخل mtcp با ۱۰۰ مگابیت
  بیش از نصف بسته‌ها را گم می‌کرد. پنجرهٔ هر کاربر که از 2.8.11 گذاشته شد (۱ مگابایت روی سرور ۲ گیگ) برای
  تأخیر مسیر کوچک بود. حالا RAM/512 بین ۲ و ۸ مگابایت است: روی یک جفت واقعی ایران-آلمان اندازه‌گیری شد، هر
  کاربر ۲۱۲ تا ۲۴۱ مگابیت (قبلاً ۷۷ تا ۹۴)، تست سرعت ۵۳۵ تا ۵۸۰ / ۸۳۳ تا ۸۵۱ (قبلاً ۳۳۵/۳۳۴)، گم‌شدن UDP حدود
  ۱٪ (قبلاً ۵۹٪)، با کمی حافظهٔ بیشتر وقتی کاربرهای کند زیادند (۶۰ کاربر: حداکثر ۱۱۵ به‌جای ۴۸ مگابایت روی ۲ گیگ).
- **GRE داخل UDP بعد از کرش با تلاش دوم برمی‌گشت** روی کرنل‌های جدید (7.0): پورت UDP که اجرای کشته‌شده باز
  گذاشته بود مال برنامهٔ دیگری حساب می‌شد. حالا فوراً دوباره استفاده می‌شود.
- **`BrokenNode update` بدون ترمینال هستهٔ قدیمی را روشن نگه می‌داشت** (با `ssh server BrokenNode update` یا از یک
  اسکریپت): نسخه را دانلود و بررسی می‌کرد و می‌گفت «Installed»، ولی هستهٔ جدید را منو نصب می‌کند که بدون ترمینال باز
  نمی‌شود. حالا نصب می‌شود (`BrokenNode apply` همین کار را دستی انجام می‌دهد).
- **تست سرعت UDP ممکن بود ۰ مگابیت نشان دهد** وقتی ۲ ثانیهٔ اول چند بسته گم می‌شد (راه افتادن یک جریان تازه):
  کمترین سرعت را دوباره امتحان می‌کند، و مسیری که در همهٔ سرعت‌ها بسته گم می‌کند با درصد واقعی‌اش نشان داده می‌شود.

---

## 2.8.19

### Fixed
- **udp and icmp tunnels reordered packets.** Four goroutines read the
  tunnel device in turn and sent what each read at once, so about one packet
  in nine of a connection crossed out of order (measured on a burst of 4000
  datagrams); TCP inside the tunnel takes that for loss. One reader now keeps
  the order, and it is also faster and lighter (veth, median of three: 82-89
  instead of 73-80 MiB/s, 30-32 instead of 36-40 CPU-seconds per GiB).
- **UDP bursts were dropped at the Iran server on udp, icmp and tcptun.**
  Their UDP port forwarding kept the system's small default socket buffers,
  unlike every other transport: a burst from a game or a call overflowed them
  (1100 of 4000 datagrams in the test). They get the same buffers and priority
  as the others now.
- **A kernel tunnel killed outright left things behind.** When it was then
  deleted or replaced instead of started again, its network device, its UDP
  port inside UDP and GRO off on the network card stayed until a reboot. The
  cleanup that runs after every stop and in the health check now removes them,
  and only what this program made and nothing uses any more.
- Clearer logs: a packet tunnel that cannot send (a firewall, no route, a
  packet too large) now says so; tcptun says when it refuses a connection
  from an address other than the other server's; a kernel without the socket
  match no longer prints a bare iptables error at every start.
- Changing a tunnel to or from tcptun resets a hand-set MTU to automatic.
- golang.org/x/net updated to v0.62.0 (two advisories; not reachable from
  BrokenNode's code).

---

## فارسی — 2.8.19

### رفع اشکال
- **تانل‌های udp و icmp ترتیب بسته‌ها را به هم می‌زدند.** چهار گوروتین به نوبت از دستگاه تانل می‌خواندند
  و هر کدام همان لحظه می‌فرستاد، پس حدود یک بسته از هر نُه بستهٔ یک اتصال جابه‌جا می‌رسید (روی ۴۰۰۰ بسته
  اندازه‌گیری شد) و TCP داخل تانل آن را گم‌شدن بسته حساب می‌کرد. حالا یک خواننده ترتیب را نگه می‌دارد و
  سریع‌تر و سبک‌تر هم هست (روی veth، میانهٔ سه بار: ۸۲ تا ۸۹ به‌جای ۷۳ تا ۸۰ مگابایت بر ثانیه، و ۳۰ تا ۳۲ به‌جای
  ۳۶ تا ۴۰ ثانیهٔ پردازنده برای هر گیگابایت).
- **انفجار بسته‌های UDP روی سرور ایران در udp، icmp و tcptun دور ریخته می‌شد.** فورواردِ پورت UDP این‌ها
  برخلاف بقیهٔ ترنسپورت‌ها بافر کوچک پیش‌فرض سیستم را داشت و انفجار بستهٔ یک بازی یا تماس آن را پر می‌کرد
  (۱۱۰۰ از ۴۰۰۰ بسته در تست). حالا همان بافر و اولویت بقیه را دارد.
- **تانل کرنل که یکباره کشته می‌شد چیزهایی جا می‌گذاشت.** اگر بعد به‌جای روشن شدن دوباره حذف یا عوض می‌شد،
  دستگاه شبکه‌اش، پورت UDPاش (برای داخل UDP) و GRO خاموشِ کارت شبکه تا ری‌استارت سرور می‌ماند. پاک‌سازی‌ای
  که بعد از هر توقف و در health check اجرا می‌شود حالا آن‌ها را برمی‌دارد، و فقط چیزی را که خود BrokenNode
  ساخته و دیگر استفاده نمی‌شود.
- لاگ‌های روشن‌تر: تانل بسته‌ای که نمی‌تواند بفرستد (فایروال، نبودِ مسیر، بستهٔ بزرگ) حالا می‌گوید؛ tcptun
  می‌گوید وقتی اتصالی از آدرسی غیر از سرور مقابل را رد می‌کند؛ و روی کرنل بدون socket match دیگر در هر شروع
  خطای خامِ iptables چاپ نمی‌شود.
- عوض کردن تانل به tcptun یا از tcptun، MTU دستی را به خودکار برمی‌گرداند.
- golang.org/x/net به v0.62.0 بروز شد (دو هشدار امنیتی؛ از کد BrokenNode قابل دسترس نبودند).

---

## 2.8.18

### New
- **GRE: plain, inside UDP or inside TCP.** Choosing gre now asks how it
  travels between the servers. Plain and inside UDP are the kernel's GRE (as
  before, `fou_port`). The kernel cannot carry GRE in TCP, so *inside TCP*
  makes a new `tcptun` tunnel (also 17 in the transport list): the packets
  ride one TCP connection that the foreign server opens to the Iran server's
  carrier port, with aead or no encryption, reconnecting by itself. For paths
  that drop both GRE and UDP; slower than either.
- **Speed test: UDP like `iperf3 -u`.** On point-to-point tunnels (gre,
  ipip, l2tp, udp, icmp, tcptun) the speed test can now also send UDP through
  the tunnel at rising rates and show what arrives and the loss at each, then
  the highest rate with at most 2% loss in each direction. The TCP part was
  already measured through the tunnel itself; the 1 Mbit/s it showed on GRE
  inside UDP was the GRO problem fixed in 2.8.17. Both servers need 2.8.18.

---

## فارسی — 2.8.18

### جدید
- **GRE: خالص، داخل UDP یا داخل TCP.** انتخاب gre حالا می‌پرسد بین دو سرور چطور برود. خالص و داخل
  UDP همان GRE کرنل است (مثل قبل، `fou_port`). کرنل نمی‌تواند GRE را داخل TCP ببرد، پس *داخل TCP* یک
  تانل جدید `tcptun` می‌سازد (در فهرست ترنسپورت‌ها هم شمارهٔ ۱۷): بسته‌ها روی یک اتصال TCP می‌روند که
  سرور خارج به پورت سرور ایران باز می‌کند، با رمزنگاری aead یا بدون آن، و خودش دوباره وصل می‌شود. برای
  مسیرهایی که هم GRE و هم UDP را می‌بندند؛ از هر دو کندتر است.
- **تست سرعت: UDP مثل `iperf3 -u`.** روی تانل‌های نقطه‌به‌نقطه (gre، ipip، l2tp، udp، icmp، tcptun)
  تست سرعت حالا UDP را هم با سرعت‌های بالارونده از داخل تانل می‌فرستد و نشان می‌دهد چقدر رسید و چند درصد
  گم شد، و بعد بیشترین سرعت با حداکثر ۲٪ گم‌شدن در هر جهت. بخش TCP از قبل از داخل خود تانل اندازه‌گیری
  می‌شد؛ عدد ۱ مگابیتی که روی GRE داخل UDP نشان می‌داد همان مشکل GRO بود که در 2.8.17 رفع شد. هر دو
  سرور باید 2.8.18 باشند.

---

## 2.8.17

### Fixed
- **TCP through GRE inside UDP (`fou_port`).** UDP through the tunnel ran
  fine, but every TCP connection crawled at about 0.5 Mbit/s both ways,
  stuck at one packet in flight. The cause is GRO on the server's network
  card, which mishandles tunnel-inside-UDP packets on these hosts: with it
  off on both servers, TCP through the same tunnel measured 540 Mbit/s. While
  a tunnel inside UDP runs, BrokenNode now turns GRO off on the card the
  tunnel uses and turns it back on when the last such tunnel stops. A card
  whose GRO you turned off yourself is left alone. Update both servers.

---

## فارسی — 2.8.17

### رفع اشکال
- **TCP داخل GRE داخل UDP (`fou_port`).** UDP داخل تانل درست کار می‌کرد، ولی هر اتصال TCP در هر دو جهت با
  حدود ۰٫۵ مگابیت می‌خزید. علت GRO کارت شبکهٔ سرور است که بسته‌های تانلِ داخل UDP را روی این سرورها خراب
  می‌کند: با خاموش شدنش روی هر دو سرور، TCP داخل همان تانل ۵۴۰ مگابیت اندازه‌گیری شد. حالا تا وقتی تانلِ
  داخل UDP روشن است BrokenNode خودش GRO را روی همان کارت شبکه خاموش می‌کند و وقتی آخرین چنین تانلی
  متوقف شد دوباره روشنش می‌کند. اگر خودتان GRO را خاموش کرده باشید دست نمی‌خورد. هر دو سرور را بروز کنید.

---

## 2.8.16

### Fixed
- **UDP through a kernel tunnel (gre, gretap, ipip, l2tp).** On the foreign
  server every UDP service that ties its socket to the sender after the
  first packet — iperf3, many game and QUIC servers — got that first packet
  and nothing after it: each later one was answered with "port unreachable"
  (measured on a real GRE-inside-UDP tunnel: 0 bytes, while ping worked). A
  service listening on 0.0.0.0 now receives the tunnel's traffic directly;
  only one bound to 127.0.0.1 alone still goes through the address
  rewrite. Update the foreign server.

---

## فارسی — 2.8.16

### رفع اشکال
- **UDP داخل تانل‌های کرنل (gre، gretap، ipip، l2tp).** روی سرور خارج، هر سرویس UDP که بعد از اولین بسته
  سوکتش را به فرستنده وصل می‌کند (iperf3، خیلی از سرورهای بازی و QUIC) فقط همان بستهٔ اول را می‌گرفت و
  جواب بقیه "port unreachable" بود (روی یک تانل واقعی GRE داخل UDP اندازه‌گیری شد: ۰ بایت، در حالی که
  پینگ کار می‌کرد). حالا سرویسی که روی 0.0.0.0 گوش می‌دهد ترافیک تانل را مستقیم می‌گیرد و فقط سرویسی که
  تنها روی 127.0.0.1 است از مسیر تغییر آدرس می‌گذرد. سرور خارج را بروز کنید.

---

## 2.8.15

### New
- **GRE inside UDP (`fou_port`).** Many paths drop GRE's own protocol (IP
  protocol 47) while UDP passes: the tunnel came up on both servers, the
  servers pinged each other, and nothing went through. With `fou_port` the
  same kernel tunnel (gre, gretap, ipip, sit) travels inside UDP to that
  port, at the same speed. Asked when a tunnel is created; also in Tune; the
  share code carries it. The health check now says so when a tunnel's own
  protocol is the likely problem, and checks the firewall for the UDP port.

---

## فارسی — 2.8.15

### جدید
- **GRE داخل UDP (`fou_port`).** خیلی از مسیرها خود پروتکل GRE (شمارهٔ ۴۷) را می‌بندند ولی UDP را رد
  می‌کنند: تانل روی هر دو سرور بالا می‌آمد، سرورها همدیگر را پینگ می‌کردند، ولی چیزی از تانل رد نمی‌شد.
  با `fou_port` همان تانل کرنل (gre، gretap، ipip، sit) داخل UDP روی آن پورت می‌رود، با همان سرعت.
  موقع ساختن تانل پرسیده می‌شود، در Tune هم هست، و کد اشتراک منتقلش می‌کند. گزارش عیب‌یابی هم حالا
  وقتی مشکل از بسته بودن خود پروتکل تانل است این را می‌گوید، و فایروال را برای آن پورت UDP چک می‌کند.

---

## 2.8.14

### Changed
- **The share line asks nothing on the other server.** Pasted as printed
  (`BrokenNode import …` or the install line), every question it could raise
  takes its usual answer, shown on the screen: a tunnel name already taken
  there gets a free one, the same tunnel is updated, a point-to-point tunnel
  behind NAT uses that server's own address, and a line pasted back on the
  server that made it is refused. Still asked: the user ports when the line
  comes from the foreign server, and a backup that would open a proxy without
  a password. Pasted at the menu's prompt, the questions are asked as before.
- **An update is complete.** Rolling the core back (menu 7, `BrokenNode
  rollback`, `BrokenNode unpin`) is removed: no older core is kept, and a
  server that 2.8.13 left on an older core is brought up to date at the next
  start or update.

---

## فارسی — 2.8.14

### تغییرات
- **خط اشتراک روی سرور دوم هیچ سؤالی نمی‌پرسد.** وقتی همان‌طور که چاپ شده paste شود (`BrokenNode import …`
  یا خط نصب)، هر سؤالی که پیش بیاید جواب معمولش را می‌گیرد و روی صفحه نشان داده می‌شود: اسمی که آن‌جا
  گرفته شده یک اسم آزاد می‌گیرد، همان تانل به‌روز می‌شود، تانل نقطه‌به‌نقطه پشت NAT آدرس خود آن سرور را
  می‌گیرد، و خطی که روی همان سرور سازنده paste شود رد می‌شود. هنوز پرسیده می‌شود: پورت‌های کاربران وقتی
  خط از سرور خارج آمده، و پشتیبانی که پروکسی بدون رمز باز می‌کند. اگر کد در منو paste شود، سؤال‌ها مثل
  قبل پرسیده می‌شوند.
- **به‌روزرسانی کامل است.** برگرداندن هسته (گزینهٔ 7 منو، `BrokenNode rollback`، `BrokenNode unpin`) حذف
  شد: هیچ هستهٔ قدیمی‌ای نگه داشته نمی‌شود، و سروری که 2.8.13 روی هستهٔ قدیمی گذاشته بود در اجرای بعدی
  منو یا به‌روزرسانی بعدی به نسخهٔ جدید می‌رسد.

---

## 2.8.13

**Update both servers.** The security fix and the half-close fix take effect
only when both ends run 2.8.13; an updated end still works with an older one.

### Security
- **tls (self-signed) and reality: an attacker on the path between the two
  servers could read and change the tunnel.** The dialing end cannot verify a
  self-signed (or reality's) certificate, and the token check did not cover
  the TLS session, so a device that ended the TLS on both sides and passed the
  token check along was trusted by both servers and saw every connection in
  the clear. The token check is now bound to the TLS session itself: such a
  device gets nothing, and both servers log that the token differs or the TLS
  is being intercepted. Until the other server is updated too, the updated one
  logs once that the tunnel is still exposed. aead was not affected.
- **The installer never installs files it could not verify.** Without a
  SHA-256 tool it used to install unchecked; it now stops and says which tool
  to install. Downloads stay on https (a redirect to http is refused).
- Built with Go 1.26.10 (crypto/x509 fix, GO-2026-6809).

### Fixed
- **Cut-off replies on every multiplexed transport** (tcp, mtcp, ws, kcp, …).
  A user program that finishes sending and closes its sending side before the
  reply arrives (common for scripted HTTP, uploads, rsync, `nc -N`) got only
  part of the reply. Three causes, including a bug in the smux library (fixed
  in a bundled copy). Both ends must be updated.
- **kcp comes back in about a second after the link between the servers
  drops**, instead of about 20 seconds: a failed send now ends the dead link
  at once.
- **After an outage, users are no longer sent down links the other server has
  already given up** (mtcp, kcp): the relay prefers links it still hears from.
- **A tunnel never deletes a network interface it did not create.** Starting a
  kernel or packet tunnel deleted any device with its name (tun_name), taken
  for a leftover — wg0, docker0, another VPN's tun0, or another running
  tunnel's device. Now only a leftover of BrokenNode's own is removed; anything
  else stops the start with the reason.
- Settings a config has that this release does not know are named in a
  warning (a typo used to be ignored silently). A point-to-point tunnel whose
  local_ip and remote_ip are the same address is refused.
- A backup code shows each proxy it would open (and whether it has a
  password) before restoring; one with an open proxy asks with "No" as the
  default. A setting stored as null in a backup survives the round trip.
- The menu run from a script whose input has ended no longer asks for the
  user ports for ever when the default list clashes with another tunnel.
- A tunnel started right after another tunnel on its ports was killed is no
  longer refused as if that one still ran.
- The SOCKS5 proxy refuses a destination name that cannot be dialed (such as
  `]`) at once, as the HTTP proxy already did, instead of sending it through
  the tunnel to fail there.

### New
- **Roll back the core:** `BrokenNode rollback` (or menu 7) puts the previous
  core back, keeps it there across menu starts and restarts the tunnels;
  `BrokenNode unpin` or Update ends that.

---

## فارسی — 2.8.13

**هر دو سرور را به‌روز کن.** رفع مشکل امنیتی و رفع قطع‌شدن پاسخ‌ها فقط وقتی اثر دارد که هر دو طرف
2.8.13 باشند؛ طرف به‌روزشده با طرف قدیمی هم کار می‌کند.

### امنیتی
- **tls (خودامضا) و reality: کسی که روی مسیر بین دو سرور است می‌توانست تانل را بخواند و تغییر دهد.**
  طرفی که وصل می‌شود گواهی خودامضا (و گواهی reality) را نمی‌تواند بررسی کند، و بررسی توکن به خود
  نشست TLS گره نخورده بود؛ دستگاهی که TLS را از هر دو طرف باز می‌کرد و بررسی توکن را دست‌نخورده
  رد می‌کرد، مورد اعتماد هر دو سرور بود و همهٔ اتصال‌ها را بدون رمز می‌دید. حالا بررسی توکن به خود
  نشست TLS گره خورده است: چنین دستگاهی هیچ چیز به دست نمی‌آورد و هر دو سرور در لاگ می‌نویسند که
  توکن فرق دارد یا TLS در مسیر شنود می‌شود. تا وقتی سرور دیگر هم به‌روز نشده، سرور به‌روزشده یک بار
  می‌نویسد که تانل هنوز در معرض است. aead تحت تأثیر نبود.
- **نصب‌کننده هیچ‌وقت فایل تأییدنشده نصب نمی‌کند.** بدون ابزار SHA-256 قبلاً بدون بررسی نصب می‌کرد؛
  حالا متوقف می‌شود و می‌گوید چه چیزی نصب شود. دانلودها روی https می‌مانند (ریدایرکت به http رد می‌شود).
- ساخته‌شده با Go 1.26.10 (رفع مشکل crypto/x509، GO-2026-6809).

### رفع‌شده
- **پاسخ‌های نصفه روی همهٔ ترنسپورت‌های مالتی‌پلکس** (tcp، mtcp، ws، kcp، …). برنامه‌ای که ارسالش
  تمام می‌شود و قبل از رسیدن پاسخ سمت ارسالش را می‌بندد (رایج در HTTP اسکریپتی، آپلود، rsync،
  `nc -N`) فقط بخشی از پاسخ را می‌گرفت. سه علت داشت، از جمله یک باگ در کتابخانهٔ smux (در یک نسخهٔ
  همراه رفع شده). هر دو طرف باید به‌روز شوند.
- **kcp بعد از قطع‌شدن ارتباط بین دو سرور حدود یک ثانیه‌ای برمی‌گردد**، نه حدود ۲۰ ثانیه: ارسالِ
  ناموفق حالا لینک مرده را فوراً می‌بندد.
- **بعد از قطعی، کاربرها دیگر به لینک‌هایی که سرور دیگر رهایشان کرده فرستاده نمی‌شوند** (mtcp،
  kcp): رله لینک‌هایی را ترجیح می‌دهد که هنوز از آن‌ها چیزی می‌شنود.
- **تانل هیچ‌وقت اینترفیس شبکه‌ای را که خودش نساخته پاک نمی‌کند.** روشن‌کردن تانل کرنلی یا پکتی هر
  دستگاهی با همان نام (tun_name) را به‌عنوان باقی‌مانده پاک می‌کرد — wg0، docker0، tun0 یک VPN
  دیگر، یا دستگاه تانلی که در حال کار است. حالا فقط باقی‌ماندهٔ خود BrokenNode پاک می‌شود؛ هر چیز
  دیگری روشن‌شدن را با ذکر دلیل متوقف می‌کند.
- تنظیماتی در کانفیگ که این نسخه نمی‌شناسد در یک هشدار نام برده می‌شوند (غلط تایپی قبلاً بی‌صدا
  نادیده گرفته می‌شد). تانل نقطه‌به‌نقطه‌ای که local_ip و remote_ip آن یکی است رد می‌شود.
- کد پشتیبان قبل از بازگردانی هر پروکسی‌ای را که باز می‌کند (و این‌که رمز دارد یا نه) نشان می‌دهد؛
  اگر پروکسی باز بدون رمز داشته باشد، پیش‌فرض سؤال «نه» است. تنظیمی که در پشتیبان null ذخیره شده
  سالم برمی‌گردد.
- منو وقتی از اسکریپتی اجرا شود که ورودی‌اش تمام شده، اگر پورت‌های پیش‌فرض با تانل دیگری تداخل داشته
  باشند دیگر سؤال پورت‌ها را بی‌پایان تکرار نمی‌کند.
- تانلی که درست بعد از kill شدن تانل دیگری روی همان پورت‌ها روشن شود، دیگر طوری رد نمی‌شود که انگار
  آن تانل هنوز در حال کار است.
- پروکسی SOCKS5 مقصدی را که نمی‌شود به آن وصل شد (مثل `]`) همان اول رد می‌کند، همان‌طور که پروکسی
  HTTP از قبل می‌کرد، به‌جای این‌که آن را از تانل بفرستد تا آن‌جا شکست بخورد.

### جدید
- **برگرداندن هسته:** `BrokenNode rollback` (یا گزینهٔ 7 منو) هستهٔ قبلی را برمی‌گرداند، با شروع
  دوبارهٔ منو هم همان می‌ماند و تانل‌ها را ری‌استارت می‌کند؛ `BrokenNode unpin` یا Update این را تمام می‌کند.

---

## 2.8.12

### New
- **Share codes.** After you create a tunnel the manager prints one line to
  paste into the other server's terminal: it sets up that end — transport,
  encryption, token, direction, tunnel addresses, keys, the address to dial —
  mirrored for that side, and starts it. Works from either end; on a server
  without BrokenNode the same line installs it first; pasted where the tunnel
  already exists it updates it in place. Also under Manage tunnels → 19) Share
  code, and the new main menu item 6) Share codes.
- **Backup codes.** 6) Share codes → 2) gives one line with every tunnel on
  the server. Pasted on a new server (when the old one's IP is filtered) it
  rebuilds them all — stopped ones stay stopped — and prints a line for each
  other server that has to learn the new IP.
- A code is a short line such as `2XTQE9-7Ry49o-HcbpAz-…` (about 60
  characters for a tunnel), with a checksum: a mistyped or half-copied code
  is refused, never half-imported. New tunnels get 16-character tokens, which
  keeps their codes short.
- Command line: `BrokenNode share <tunnel>`, `BrokenNode backup`,
  `BrokenNode import <code>`; the installer passes its arguments on, so
  `bash <(curl ... install.sh) import <code>` installs and imports.

### Fixed
- **A kernel tunnel on a server without iptables** no longer comes up
  "connected" while forwarding nothing: it stops with "iptables is not
  installed … apt install -y iptables", and Diagnose says the same instead of
  "restart it".

---

## فارسی — 2.8.12

### جدید
- **کد اشتراک.** بعد از ساختن هر تانل، منو یک خط چاپ می‌کند که در ترمینال سرور دوم paste می‌شود و
  طرف دیگر تانل را می‌سازد — ترنسپورت، رمزنگاری، توکن، جهت، آدرس‌های تانل، کلیدها و آدرسی که باید
  به آن وصل شود — برای آن طرف برعکس‌شده، و روشنش می‌کند. از هر دو طرف کار می‌کند؛ روی سروری که
  BrokenNode ندارد همان خط اول نصبش می‌کند؛ اگر تانل از قبل باشد همان را به‌روز می‌کند. در Manage
  tunnels ← 19) Share code و گزینهٔ جدید 6) Share codes در منوی اصلی هم هست.
- **کد پشتیبان.** 6) Share codes ← 2) یک خط با همهٔ تانل‌های سرور می‌دهد. روی سرور جدید (وقتی آی‌پی
  قبلی فیلتر شد) paste کن: همه دوباره ساخته می‌شوند — تانل‌های خاموش خاموش می‌مانند — و برای هر سرور
  دیگری که باید آی‌پی جدید را بداند یک خط چاپ می‌شود.
- کد یک خط کوتاه است مثل `2XTQE9-7Ry49o-HcbpAz-…` (برای یک تانل حدود ۶۰ کاراکتر) با checksum:
  کدی که اشتباه تایپ یا نصفه کپی شود رد می‌شود و هیچ‌وقت نصفه import نمی‌شود. تانل‌های جدید توکن
  ۱۶ کاراکتری می‌گیرند تا کدشان کوتاه بماند.
- خط فرمان: `BrokenNode share <tunnel>`، `BrokenNode backup`، `BrokenNode import <code>`؛ نصب‌کننده
  آرگومان‌ها را به منو می‌دهد، پس `bash <(curl ... install.sh) import <code>` نصب و import را یک‌جا انجام می‌دهد.

### رفع‌شده
- **تانل کرنلی روی سروری که iptables ندارد** دیگر «وصل» نشان داده نمی‌شود در حالی که هیچ پورتی را
  رد نمی‌کند: با پیام «iptables is not installed … apt install -y iptables» متوقف می‌شود و Diagnose
  هم همین را می‌گوید، نه «ری‌استارت کن».

---

## 2.8.11

### Fixed
- **mtcp uses far less memory.** Every mtcp link is its own smux session, one
  per concurrent user connection, and each got the full 16/8 MB windows (more
  on large servers). Users who read slower than the tunnel delivers — a weak
  mobile link — fill them: 60 such users held 310-342 MB on the relay where
  tcp held 52 MB and tcpnomux 35 MB, and a relay of 1-2 GB with a few hundred
  users runs out of memory and stalls. Unless `smux_recv_mb` / `smux_stream_mb`
  are set, mtcp's windows now scale with RAM, 1 MB per stream on a server of
  less than 4 GB and at most 4 MB: the same 60 users hold 43 MB. A connection carries
  about window ÷ ping (1 MB: ~70 Mbit/s at 120 ms); each has a link of its own.
  Update both servers: each end buffers with its own windows.
- **A path that goes silent is reported as such.** When nothing arrives from
  the other end for the keepalive window (a filter dropping the traffic, a
  dead route), the disconnect line said "session closed locally (restart or
  reconfiguration)"; it now says "keepalive timeout — no data from the peer".
  Same for kcp's silence watchdog.
- **A dial that times out after the tunnel had been up** no longer tells you to
  open the port in the firewall (it was open — the tunnel used it): it says
  the server answered earlier and packets between the servers are being
  dropped on the way, and that it reconnects by itself when that clears.
- **mtcp: one dial-error line per 10 s** instead of one per link — a dropped
  tunnel redials every link at once, which wrote dozens of identical lines a
  second; the line now counts the ones held back.

### Tests
- `TestMtcpWindowsAreSmallByDefault`; `TestSlowReadersMemory` (end-to-end,
  `BN_SLOWREAD=1`) measures what slow-reading users cost each transport.
- `TestPathGoesDark` (end-to-end): an mtcp tunnel whose path is cut for 40 s
  comes back by itself within a second of the path, and the log says what
  happened.

---

## فارسی — 2.8.11

### رفع‌شده
- **mtcp خیلی کمتر حافظه مصرف می‌کند.** هر لینک mtcp یک session جداگانهٔ smux است، یکی برای هر
  اتصال همزمان کاربر، و هر کدام پنجرهٔ کامل ۱۶/۸ مگابایت می‌گرفت (روی سرورهای بزرگ بیشتر). کاربرانی که
  کندتر از تانل داده را می‌خوانند — اینترنت ضعیف موبایل — این پنجره‌ها را پر می‌کنند: ۶۰ کاربر این‌چنینی
  روی رله ۳۱۰ تا ۳۴۲ مگابایت گرفتند، در حالی که tcp ۵۲ و tcpnomux ۳۵ مگابایت؛ و رلهٔ ۱ تا ۲ گیگابایتی
  با چند صد کاربر حافظه کم می‌آورد و قفل می‌شود. اگر `smux_recv_mb` / `smux_stream_mb` تنظیم نشده
  باشند، پنجره‌های mtcp حالا با RAM تغییر می‌کنند، ۱ مگابایت برای هر stream روی سرور کمتر از ۴ گیگابایت و
  حداکثر ۴ مگابایت: همان ۶۰ کاربر ۴۳ مگابایت می‌گیرند. هر اتصال حدود پنجره ÷ پینگ سرعت دارد
  (۱ مگابایت: حدود ۷۰ مگابیت با پینگ ۱۲۰ میلی‌ثانیه)؛ هر اتصال لینک خودش را دارد. هر دو سرور را
  به‌روز کن: هر طرف با پنجره‌های خودش بافر می‌کند.
- **مسیری که ساکت می‌شود درست گزارش می‌شود.** وقتی در بازهٔ keepalive هیچ چیز از سرور مقابل
  نمی‌رسد (فیلتری که ترافیک را دور می‌ریزد، مسیر قطع)، پیام قطع می‌گفت «session closed locally
  (restart or reconfiguration)»؛ حالا می‌گوید «keepalive timeout — no data from the peer».
  برای ناظر سکوت kcp هم همین‌طور.
- **dial ای که بعد از وصل بودن تانل timeout می‌خورد** دیگر نمی‌گوید پورت را در فایروال باز کن
  (باز بود — تانل از آن استفاده می‌کرد): می‌گوید سرور قبلاً جواب داده و بسته‌ها بین دو سرور در
  مسیر دور ریخته می‌شوند، و خودش وقتی برطرف شد دوباره وصل می‌شود.
- **mtcp: هر ۱۰ ثانیه یک خط خطای dial** به جای یک خط برای هر لینک — تانلی که قطع می‌شود همهٔ
  لینک‌ها را با هم دوباره dial می‌کند و ده‌ها خط یکسان در ثانیه می‌نوشت؛ حالا خط، تعداد خط‌های
  نوشته‌نشده را می‌گوید.

### تست‌ها
- `TestMtcpWindowsAreSmallByDefault`؛ `TestSlowReadersMemory` (end-to-end، با `BN_SLOWREAD=1`)
  هزینهٔ کاربران کندخوان را برای هر ترنسپورت اندازه می‌گیرد.
- `TestPathGoesDark` (end-to-end): تانل mtcp که مسیرش ۴۰ ثانیه قطع می‌شود، کمتر از یک ثانیه بعد
  از برگشتن مسیر خودش برمی‌گردد، و لاگ درست می‌گوید چه شد.

---

## 2.8.10

From a full re-audit of the source; every fix comes with a test that failed
before it. Works with an older release on the other server in both
directions (tested against the published 2.8.4 and 2.8.6–2.8.9 over aead and
tls, and over reality from 2.8.6, the first published release with it); update
both servers to get every fix.

### Fixed
- **reality: the server that dials now requires the other to prove it holds
  the token** (the BN3 mutual-auth proof), as it already did over `none` and
  `tls` — the foreign server in reverse mode, the relay in direct mode. The
  reality client accepts any certificate, so someone in the middle could
  terminate the TLS and pose as the listening server. Every release with
  reality already sends the proof.
- **UDP ports of the relay** no longer freeze for every user while an idle
  session on a stalled link is being closed.
- **tcpnomux: after the relay restarts, the pool refills at once.** It used to
  wait out a one-second pause first, so users arriving right after the relay
  came back waited about a second each.
- **udp/icmp tunnels: a forwarded port another program holds is retried** and
  shown in red in the menu, as the other transports' ports are; IPv6 users get
  in too. It used to be tried once.
- **l2tp: a tunnel no longer deletes another running tunnel that uses the same
  tunnel id**; it says so and stops instead. (Two relays with the same id for
  one foreign server used to cut each other in a loop.)
- **The "other server runs an older release" warning** no longer appears when
  the link merely dropped during the version check.
- **pad**: the padding is random instead of zeros, which with encryption
  `none` was a pattern DPI could match.
- **Proxy (HTTP CONNECT)**: a destination that is not host:port is refused
  with 400 instead of being sent to the foreign server (found by fuzzing).
- The foreign server refuses streams it does not know instead of dialing
  them as TCP connections to the service.
- Diagnose reads at most 512 bytes of a port's answer.
- Manager: on a relay with the proxy on, *Port-forwards* can remove the last
  forwarded port (the proxy alone carries the users); elsewhere the refusal
  now points to proxy mode.
- Config check: the `socks` address is validated; the encryption error lists
  `reality`.

### Tests
- `scripts/menu_test.sh` drives the menu's create/edit flows with scripted
  answers and has the core check every config they write; it runs in CI.
- Fuzz targets for the proxy handshake, pad framing and the ClientHello
  parsers.
- The end-to-end mixed-version test required the "older than 2.8.6" warning,
  which cannot appear once the published release itself is 2.8.6 or newer;
  it now expects what the old binary's version calls for, covers tls and
  reality as well, and passes against 2.8.4 and 2.8.6–2.8.9 both ways round.

---

## فارسی — 2.8.10

حاصل بازبینی کامل دوبارهٔ سورس؛ هر رفع با تستی همراه است که پیش از آن شکست می‌خورد.
با نسخهٔ قدیمی‌تر روی سرور دیگر در هر دو جهت کار می‌کند (با نسخه‌های منتشرشدهٔ 2.8.4 و
2.8.6 تا 2.8.9 روی aead و tls، و روی reality از 2.8.6 که اولین نسخهٔ منتشرشدهٔ دارای آن است،
تست شد)؛ برای گرفتن همهٔ رفع‌ها هر دو سرور را به‌روز کن.

### رفع‌شده
- **reality: سروری که وصل می‌شود (dial می‌کند) حالا از سرور دیگر اثبات توکن را می‌خواهد**
  (اثبات mutual-auth در BN3)، همان‌طور که در `none` و `tls` می‌خواست — در حالت reverse
  سرور خارج و در حالت direct رله. کلاینت reality هر گواهی را می‌پذیرد، پس کسی در مسیر
  می‌توانست TLS را باز کند و خود را جای سرور مقابل جا بزند. همهٔ نسخه‌های دارای reality
  این اثبات را از قبل می‌فرستند.
- **پورت‌های UDP رله** دیگر هنگام بستن یک session بیکار روی لینک گیرکرده برای همهٔ
  کاربران قفل نمی‌شوند.
- **tcpnomux: بعد از ری‌استارت رله، pool فوراً پر می‌شود.** قبلاً اول یک ثانیه صبر می‌کرد
  و کاربرانی که درست بعد از برگشتن رله می‌آمدند هر کدام حدود یک ثانیه منتظر می‌ماندند.
- **تانل‌های udp/icmp: پورتی که برنامهٔ دیگری گرفته دوباره امتحان می‌شود** و در منو
  قرمز نشان داده می‌شود، مثل پورت‌های بقیهٔ ترنسپورت‌ها؛ کاربر IPv6 هم وصل می‌شود.
  قبلاً فقط یک بار امتحان می‌شد.
- **l2tp: تانل دیگر تانل در حال اجرای دیگری با همان tunnel id را پاک نمی‌کند**؛ پیام
  می‌دهد و متوقف می‌شود. (دو رله با id یکسان برای یک سرور خارج همدیگر را در حلقه قطع
  می‌کردند.)
- **هشدار «سرور دیگر نسخهٔ قدیمی‌تر دارد»** دیگر وقتی فقط لینک وسط بررسی نسخه قطع شده
  ظاهر نمی‌شود.
- **pad**: padding تصادفی است نه صفر، که با رمزنگاری `none` الگویی قابل تشخیص برای DPI بود.
- **پروکسی (HTTP CONNECT)**: مقصدی که host:port نیست با 400 رد می‌شود و به سرور خارج
  فرستاده نمی‌شود (با fuzzing پیدا شد).
- سرور خارج stream ناشناخته را رد می‌کند و آن را به‌عنوان اتصال TCP به سرویس dial نمی‌کند.
- Diagnose حداکثر ۵۱۲ بایت از پاسخ یک پورت را می‌خواند.
- منیجر: روی رله‌ای که پروکسی‌اش روشن است، *Port-forwards* می‌تواند آخرین پورت فوروارد را هم
  حذف کند (کاربران فقط از پروکسی رد می‌شوند)؛ در بقیهٔ حالت‌ها پیام رد، حالت پروکسی را پیشنهاد می‌دهد.
- بررسی کانفیگ: آدرس `socks` اعتبارسنجی می‌شود؛ پیام خطای رمزنگاری `reality` را هم نام می‌برد.

### تست‌ها
- `scripts/menu_test.sh` مسیرهای ساخت و ویرایش منو را با پاسخ‌های از پیش نوشته اجرا
  می‌کند و هسته هر کانفیگی را که می‌نویسند چک می‌کند؛ در CI اجرا می‌شود.
- fuzz برای handshake پروکسی، قاب‌بندی pad و پارسرهای ClientHello.
- تست end-to-end نسخه‌های مختلط هشدار «older than 2.8.6» را می‌خواست که وقتی خود نسخهٔ
  منتشرشده 2.8.6 یا جدیدتر است دیگر ظاهر نمی‌شود؛ حالا همان پیامی را انتظار دارد که نسخهٔ
  باینری قدیمی ایجاب می‌کند، tls و reality را هم پوشش می‌دهد، و با 2.8.4 و 2.8.6 تا 2.8.9 در هر
  دو جهت قبول می‌شود.

---

## 2.8.9

### Changed
- **The proxy lives only under *Connection direction*.** The separate
  *Manage → 19) Proxy* item is gone. *Manage → 13) Change direction* now offers
  the same three choices as creating a tunnel — reverse, direct, proxy — so the
  proxy is switched on or off there, and picking 3) proxy again changes its port
  and login. Switching to proxy removes the port forwards (proxy mode has
  none); switching back asks for them.

---

## فارسی — 2.8.9

### تغییر
- **پروکسی فقط در بخش *Connection direction* است.** گزینهٔ جداگانهٔ *Manage ← 19) Proxy*
  حذف شد. *Manage ← 13) Change direction* حالا همان سه گزینهٔ ساخت تانل را دارد (reverse،
  direct، proxy): پروکسی همان‌جا روشن یا خاموش می‌شود و انتخاب دوبارهٔ 3) proxy پورت و رمز
  آن را عوض می‌کند. رفتن به حالت پروکسی فوروارد پورت‌ها را حذف می‌کند (حالت پروکسی فوروارد
  ندارد)؛ برگشتن از آن دوباره پورت‌ها را می‌پرسد.

---

## 2.8.8

### Changed
- **The proxy is now chosen under *Connection direction*, as 3) proxy**, next to
  reverse and direct, instead of a separate yes/no question later. It asks the
  proxy port, username and password, then which server connects (reverse or
  direct), and sets up no port forwards. Pick 3) proxy on the foreign server
  too. *Manage → 19) Proxy* still changes it later.
- The transport menu's first group was labelled "proxy (users connect to a
  port)", which read like the SOCKS proxy. It is now "stream transports (users
  connect to a forwarded port)".

---

## فارسی — 2.8.8

### تغییر
- **پروکسی حالا در بخش *Connection direction* به‌عنوان گزینهٔ 3) proxy** کنار reverse و
  direct انتخاب می‌شود، نه با یک سؤال بله/خیر جداگانه در ادامه. پورت، نام کاربری و رمز
  پروکسی را می‌پرسد، بعد اینکه کدام سرور وصل شود (ریورس یا دایرکت)، و فوروارد پورت
  نمی‌سازد. روی سرور خارج هم 3) proxy را انتخاب کنید. *Manage ← 19) Proxy* همچنان برای
  تغییر بعدی است.
- عنوان گروه اول منوی ترنسپورت «proxy (users connect to a port)» بود که با پروکسی SOCKS
  اشتباه گرفته می‌شد. حالا «stream transports (users connect to a forwarded port)» است.

---

## 2.8.7

### New
- **Every setting is asked in the menu, and can be changed later.** Creating a
  tunnel now also asks for:
  - `reality` as an encryption choice, with the real site it borrows
    (`reality_dest`);
  - on the end that connects: the browser fingerprint (`tls_fingerprint`) for
    tls, and splitting the ClientHello (`tls_fragment`) for tls and reality;
  - padding (`pad`);
  - on the Iran server, an optional SOCKS5/HTTP proxy (`socks`) with a login.
    Port forwards become optional when the proxy is on.
- **Manage → a tunnel → 14) Encryption & stealth:** change the encryption layer,
  the token, the tls name and ALPN, the reality site, the fingerprint, the
  fragment and padding.
- **Manage → a tunnel → 19) Proxy** (Iran server): turn the proxy on or off,
  change its port and login.
- **Tune settings** now also covers the ws path and headers, `links_max`,
  `links_per_link`, `pool_min_idle`, `smux_frame_kb`, and for point-to-point
  tunnels the two IPs, the tunnel addresses, the gre key, the l2tp ids, encap
  and port, and the carrier port.
- **Change peer IP** works for point-to-point tunnels too (`remote_ip`).

### Fixed
- Changing the transport away from ws no longer leaves its `ws_*` settings in
  the config. Switching the encryption layer drops the old layer's settings
  (tls, reality, fragment) and asks the new layer's questions.

### Note
- In the encryption menu `none` is now 5 (4 is `reality`).

---

## فارسی — 2.8.7

### جدید
- **همهٔ تنظیمات در منو پرسیده می‌شوند و بعداً قابل تغییرند.** ساخت تانل حالا این‌ها را
  هم می‌پرسد:
  - `reality` به‌عنوان یک گزینهٔ رمزنگاری، با سایت واقعی‌ای که از آن استفاده می‌کند
    (`reality_dest`)؛
  - روی طرفی که وصل می‌شود: اثرانگشت مرورگر (`tls_fingerprint`) برای tls، و
    تکه‌تکه کردن ClientHello (`tls_fragment`) برای tls و reality؛
  - padding (`pad`)؛
  - روی سرور ایران، پروکسی اختیاری SOCKS5/HTTP (`socks`) با نام کاربری و رمز. با
    روشن بودن پروکسی، فوروارد پورت اختیاری است.
- **Manage ← یک تانل ← 14) Encryption & stealth:** تغییر لایهٔ رمزنگاری، توکن، نام و
  ALPN در tls، سایت reality، اثرانگشت، fragment و padding.
- **Manage ← یک تانل ← 19) Proxy** (سرور ایران): روشن/خاموش کردن پروکسی و تغییر
  پورت و نام کاربری و رمز.
- **Tune settings** حالا این‌ها را هم دارد: مسیر و هدرهای ws، `links_max`،
  `links_per_link`، `pool_min_idle`، `smux_frame_kb`، و برای تانل‌های نقطه‌به‌نقطه دو
  IP، آدرس‌های تانل، کلید gre، شناسه‌ها و encap و پورت l2tp، و پورت حامل.
- **Change peer IP** حالا برای تانل‌های نقطه‌به‌نقطه هم کار می‌کند (`remote_ip`).

### رفع‌شده
- عوض کردن ترنسپورت از ws دیگر تنظیمات `ws_*` را در کانفیگ جا نمی‌گذارد. عوض کردن
  لایهٔ رمزنگاری تنظیمات لایهٔ قبلی (tls، reality، fragment) را پاک می‌کند و سؤال‌های
  لایهٔ جدید را می‌پرسد.

### توجه
- در منوی رمزنگاری، `none` حالا گزینهٔ 5 است (4 شده `reality`).

---

## 2.8.6

### Fixed
- **Tunnel connected, speed test fine, but users get nothing.** A deleted
  `gre`/`ipip`/`l2tp` tunnel could leave its NAT rules behind (its stop was
  killed, or another program held the firewall lock at that moment), and they
  kept sending its ports to a tunnel that no longer existed. Now every
  firewall call waits for the lock, a stop removes every rule carrying the
  tunnel's tag (whatever form an older release wrote it in) and reports any
  it cannot, and the rules of tunnels that no longer run are swept after
  every stop (even a crash or `kill -9`), by the health check, at every
  start, when a tunnel is deleted, and by `brokennode cleanup` by hand.
  Uninstall removes every BrokenNode rule. A NAT rule another program added
  is reported with the command that removes it.
- **Two tunnels could forward the same port**; the second one's rule never
  saw a packet. A tunnel is now refused when a running one already forwards
  its port.
- **mtcp dropped about one user in five** when a burst arrived after an idle
  spell (the client closed idle links while the relay was still sending new
  users onto them). Measured over an 80 ms path: 149/200 before, 1600/1600
  after.
- **kcp took 18–20 s to recover after a relay restart**; now about 10 s.
- **udp/icmp tunnels ignored `target_host`**: a service listening on
  127.0.0.1 got nothing. They now deliver to `target_host` like the kernel
  tunnels.
- **`pad` cut throughput to a quarter** (391 Mbit/s on a 1.4 Gbit/s link);
  now 1154 Mbit/s, with the timing jitter kept for light traffic.
- A forwarded port that another program held at start was given up for good;
  it is now retried every 10 s and served as soon as it is free.
- A reality handshake that stalled had no time limit.

### New
- **Diagnose** (Manage tunnels → a tunnel → 18, or `brokennode doctor -c
  CONFIG`): checks every port end to end — served here, not taken by a NAT
  rule, open in the firewall, and reachable by the other server at
  `target_host` — and prints the command that fixes each problem.
- The menu shows in red a port that is not being served, and in yellow when
  the two servers run different releases.
- Forwarded ports accept IPv6 users as well as IPv4.
- Proxy mode on the relay: `socks` (SOCKS5 + HTTP CONNECT), with
  `socks_user` + `socks_pass` for a login.
- `tls_fragment` now works with `encryption: "reality"` too.

### Check your config
- `socks_user` and `socks_pass` are set together or not at all, and a proxy
  with no login on a public address needs `"socks_open": true`.

---

## فارسی — 2.8.6

**هر دو سرور** یک تانل را به یک نسخه آپدیت کنید: حالا دو طرف نسخهٔ هم را چک
می‌کنند و منو اگر متفاوت باشند هشدار می‌دهد.

### رفع‌شده
- **تانل وصل است و تست سرعت خوب، ولی کاربر هیچ.** تانل `gre`/`ipip`/`l2tp`
  حذف‌شده ممکن بود قوانین NAT خود را جا بگذارد و پورت‌هایش را به تانلی که دیگر
  نبود بفرستد. حالا هر فراخوانی فایروال منتظر قفل می‌ماند، توقف تانل همهٔ
  قوانینِ با برچسب آن را (به هر شکلی که نسخه‌های قبلی نوشته باشند) پاک می‌کند و
  اگر نتواند گزارش می‌دهد، و قوانین تانل‌هایی که دیگر اجرا نمی‌شوند بعد از هر
  توقف (حتی crash یا `kill -9`)، در بررسی سلامت، در هر اجرا، هنگام حذف تانل و
  با `brokennode cleanup` جارو می‌شوند. حذف کامل BrokenNode همهٔ قوانینش را پاک
  می‌کند. قانونی که برنامهٔ دیگری گذاشته با دستور حذفش گزارش می‌شود.
- **دو تانل می‌توانستند یک پورت را فوروارد کنند** و قانون دومی هیچ بسته‌ای
  نمی‌دید. حالا اگر تانلِ در حال اجرایی همان پورت را دارد، تانل جدید رد می‌شود.
- **mtcp از هر پنج کاربر یکی را می‌انداخت** وقتی بعد از مدتی بیکاری موجی از
  کاربرها می‌رسید. روی مسیر ۸۰ میلی‌ثانیه: قبلاً ۱۴۹ از ۲۰۰، حالا ۱۶۰۰ از ۱۶۰۰.
- **kcp بعد از ری‌استارت رله ۱۸ تا ۲۰ ثانیه طول می‌کشید**؛ حالا حدود ۱۰ ثانیه.
- **تانل‌های udp/icmp به `target_host` تحویل نمی‌دادند**: سرویسی که روی
  127.0.0.1 گوش می‌داد چیزی نمی‌گرفت. حالا مثل تانل‌های کرنلی تحویل می‌دهند.
- **`pad` سرعت را یک‌چهارم می‌کرد**؛ حالا تقریباً کامل (۳۹۱ ← ۱۱۵۴ مگابیت).
- پورتی که موقع شروع دست برنامهٔ دیگری بود برای همیشه رها می‌شد؛ حالا هر ۱۰ ثانیه
  دوباره امتحان می‌شود و به محض آزاد شدن سرویس می‌دهد.
- handshake گیرکردهٔ reality محدودیت زمانی نداشت.

### جدید
- **Diagnose** (مدیریت تانل‌ها ← یک تانل ← ۱۸، یا `brokennode doctor -c CONFIG`):
  هر پورت را در کل مسیر چک می‌کند و برای هر مشکل دستور رفعش را می‌دهد.
- منو پورتی را که سرویس نمی‌دهد قرمز، و نسخه‌های متفاوت دو سرور را زرد نشان می‌دهد.
- پورت‌های فوروارد حالا کاربر IPv6 را هم می‌پذیرند.
- حالت پروکسی روی رله: `socks` (SOCKS5 و HTTP CONNECT)، با `socks_user` و
  `socks_pass` برای ورود با رمز.
- `tls_fragment` حالا با `encryption: "reality"` هم کار می‌کند.

### کانفیگ خود را چک کنید
- `socks_user` و `socks_pass` باید با هم باشند یا هیچ‌کدام، و پروکسی بدون رمز روی
  آدرس عمومی `"socks_open": true` لازم دارد.
