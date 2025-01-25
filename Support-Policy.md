# Support
Our current "main" version is 1.20.1. New features will come to this version first before being ported to older/newer versions.

We try to keep the pack updated to the new versions of Minecraft and the mods available to those versions as they come out but sometimes this takes a while.

With Minecraft's new release policy, it is unfeasible to keep maintaining all small versions indefinitely, and so some versions will get sunsetted or in cases where updating takes a while, skipped. Per supported major version, there'll be at least one available minor version with active support, generally the first stable one, in addition to whatever is the latest supported version. Below, one can check whether a game version is (actively) supported and which modded version is targeted for mod compat.

| Version       | Available  | Active Support  |
| ---           | ---        | ---             |
| < 1.17        | Impossible | n/a             |
| 1.17-1.17.1   | -          | n/a             |
| 1.18-1.18.1   | -          | n/a             |
| 1.18.2        | +          | +               |
| 1.19-1.19.3   | +          | + @ 1.19.2      |
| 1.19.4        | +          | - (since 3.0.0) |
| 1.20-1.20.1   | +          | + @ 1.20.1      |
| 1.20.2        | -          | n/a             |
| 1.20.3-1.20.4 | +          | - (since 3.0.0) |
| 1.20.5-1.20.6 | +          | - (since 3.0.0) |
| 1.21-1.21.1   | +          | + @ 1.21.1      |
| 1.21.2-1.21.3 | -          | n/a             |
| 1.21.4        | +          | + @ 1.21.4      |

Versions before 1.17-pre1 will not be supported, as this is when the stepping_on property was added, unless I find a different way to implement the required tag check that isn't terribly inefficient.