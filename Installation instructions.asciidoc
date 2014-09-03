Below a few instructions for installing and starting ECA.

= How to download

If you are a GIT user, just "clone" this GIT repository in the usual way.

If you are not a GIT user and do not want to become one, you can download the software by clicking on "Download ZIP" on the bottom right of the Home screen. Unpack the ZIP in some location of your own choice.

= How to start

Open a console window:

. Windows: Use the Windows "Explorer" to go to the location where you unpacked the ZIP-file. Go to the "src" directory. Type "cmd" in the address bar.
. Mac: Start the Terminal.app (it's in the Applications/Utilities folder). Go to the folder where you unpacked the ZIP-file with "cd <folder>".
. Linux: You probably already have a console windows open. Go to the folder where you unpacked the ZIP-file with "cd <folder>".

TODO: Instructions on how to start neca.

= Tweet collections

The ECA system can stream tweet collections from files or URLs. We provide a number of tweet collections (from 2010/2011 except bata2013 and bata2014):

- _bata2013_ and _bata2014_ (default): The "batavierenrace" is an annual estafette run between Nijmegen and Enschede in The Netherlands. The tweet collection holds the tweets collected from the 2013 and the 2014 editions, respectively.
- _sports_: Collection of English tweets that discuss different sport events. Messages are classified to be sports by using OpenCalais (expect some noise).
- _sr11_: Serious Request 2011. Serious Request is a benefit event hosted the week before Christmas each year by Dutch radio station 3FM.
- _weer_: Dutch tweets about weather forecasts. The majority of the tweets record official forecasts and others represent discussions about the weather.
- _p2000_: Dutch tweets representing Alarms from the police, as reported by the P2000 system.
- _xfactor_: X Factor is a British television music competition to find new singing talent, contested by aspiring singers drawn from public auditions.

TODO: specify the URLs of the tweet collections

= Prerequisites

== Python 3.3

The ECA system needs Python 3.3 or higher.

== Recent FireFox, Chrome, Safari, Internet Explorer browser

TODO: Test it with different browsers