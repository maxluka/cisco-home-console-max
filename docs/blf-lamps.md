# Why BLF lamps need a patched Asterisk

If you have pointed a Cisco 8800-series phone at a stock Asterisk, subscribed a
line key to a hint, and watched the lamp stay dark forever while everything in
the logs looks fine, this page is why.

It is not your dialplan.

## What goes wrong

The phone subscribes to presence for the extension behind the key. Asterisk
accepts the subscription. The phone answers `200 OK`. Nothing errors anywhere,
on either side.

Then the lamp never changes.

The disagreement is in the body format. Cisco enterprise firmware asks for
`application/cpim-pidf+xml`. Stock Asterisk answers with XPIDF, which is a
legitimate presence dialect and which the phone accepts — it just does not
read it as a line state. So the phone politely acknowledges a message it has
no intention of acting on, and Asterisk has no reason to think anything failed.

Every part of this behaves correctly in isolation, which is why it costs people
an evening. There is nothing to grep for.

## The fix

The [usecallmanager patch](https://usecallmanager.nz/) teaches Asterisk to
speak Cisco's dialect: Cisco PIDF, BLF state, alerting state for the blinking
lamps on expansion modules, and Cisco's service-control notifications.

It is a **source patch**. There is no module to load and no config flag on a
stock build — Asterisk has to be compiled with it. That is the single biggest
practical fact about this whole feature, and the reason level 3 of this project
is the awkward one.

Once it is in, the phone's subscription starts getting answers it understands,
and the lamp follows house state.

## Choosing a version, which is less obvious than it looks

The patch is pinned to specific Asterisk releases, and the maintainer keeps
only the newest of each line current. Two live lines at the time of writing:

| Asterisk | Patch | Maintainer's own wording |
| --- | --- | --- |
| 20 | `cisco-usecallmanager-20.20.0.patch` | stable |
| 22 | `cisco-usecallmanager-22.10.0.patch` | "ready for testing… may not be suitable for production use" |

The trap is thinking of 20 → 22 as a version bump. **Asterisk 22 removed
`chan_sip` entirely**, so the 22 patch carries its own modernised channel
driver, with options renamed and obsolete ones dropped. If your BLF setup
lives in `sip.conf` — `cisco_usecallmanager=yes`, `notifyringing=yes`, explicit
`subscribe =` lines per watched extension — then moving to 22 is a
configuration migration, not an upgrade. Budget for it accordingly, and do not
do it to the Asterisk your household actually phones people with.

## The failure that will waste your afternoon

If you build Asterisk yourself from a Dockerfile that restricts which modules
get compiled — several Home Assistant Asterisk add-ons do exactly this, for
good reasons — then the patched source can compile perfectly while
**`chan_sip.so` is never produced at all**. The build is green. The patch is
applied. The module does not exist.

The fix is one line in the build: enable `chan_sip` explicitly alongside
`chan_pjsip`. In menuselect terms:

```
--enable chan_sip
```

A green build tells you nothing here. Check the artifact instead:

```bash
strings /usr/lib/asterisk/modules/chan_sip.so | grep -c cisco_usecallmanager
```

Anything above zero means the patch's functional code is linked in, rather than
merely sitting in the source tree.

## Verifying you actually have it

Three checks, in increasing order of how much they prove:

```bash
# 1. The module loaded at all
asterisk -rx "module show like sip"
#    expect: chan_sip.so ... Running

# 2. The directive is parsed rather than silently ignored
asterisk -rx "sip show peer YOURPHONE"
#    expect a line: Cisco Support : Yes

# 3. The lamp
#    Change the hint's state and look at the phone.
```

Check 2 is the useful one. `Cisco Support: Yes` is the field the patch's config
parser sets from `cisco_usecallmanager=yes` in the peer definition. Seeing it
populated means the directive reached the peer object instead of being dropped
as unknown, which is the exact failure a stock build gives you.

## What is verified here and what is not

Being precise, because this page will be wrong to somebody otherwise:

- **Verified:** the 22.10.0 patch applies cleanly to Asterisk 22.10.1 (101 of
  101 files, no conflicts), the tree compiles, `chan_sip.so` loads at daemon
  start with support level `extended`, and a peer declared with
  `cisco_usecallmanager=yes` reports `Cisco Support: Yes`.
- **Not verified:** a physical 8865 registering against that build and its lamp
  changing state. That needs a spare handset, which is the thing this project
  is currently waiting on.

If you get there before I do, [I would like to hear about it](https://github.com/maxluka/cisco-home-console-max/issues/new?template=01-hardware.yml).

## Where this leaves the add-on

Cisco Home Console Max drives the lamps over AMI once an Asterisk is reachable
and configured. It deliberately does not ship an Asterisk of its own — two of
them on one Home Assistant machine helps nobody, and the
[SIP-HASS](https://tech7fox.github.io/sip-hass-docs/) add-on is already the
sensible place for a PBX to live in that ecosystem.

So today: if you already run a patched Asterisk, fill in the AMI settings and
the lamps work. If you do not, level 3 is self-service until the packaging
lands.

## Credits

The patch is [usecallmanagernz/patches](https://github.com/usecallmanagernz/patches),
and none of this would exist without it. The finding about restricted module
lists came out of building against
[TECH7Fox/asterisk-hass-addons](https://github.com/TECH7Fox/asterisk-hass-addons),
which is a good add-on that simply has no reason to enable a channel driver
nobody else needs.
