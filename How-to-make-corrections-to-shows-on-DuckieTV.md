So you added a show to your DuckieTV  favourites, but you discover that some details are incorrect. How do you go about fixing this?

If the show is Anime, read this [wiki](https://github.com/SchizoDuckie/DuckieTV/wiki/FAQ#can-duckietv-search-for-anime-torrents) instead.     

First, a little background
--------------------------
As you may know, DuckieTV fetches show information from [Trakt.TV](https://trakt.tv/), which in turn uses data from [TMDB](https://www.themoviedb.org/).    
TMDB is used for the top level show info like title, year, genres, country and for all the season and episode info.     
Sidenote: Trakt.tv used to also aggregate TVDB data but on March 2021 they stopped using this source provider.

What to do
----------
Get yourself registered on [TMDB](https://www.themoviedb.org/signup) so you can submit updates to the shows! See the [TMDB Bible](https://www.themoviedb.org/bible) for details.    
Updates you make will get picked up by Trakt.TV during its update cycle, and then passed in turn to DuckieTV when it does its own update cycle (Once every 1 to 12 hours, depending on your settings).

NOTE: It can take up to a few days before Trakt.tv updates a series info, but if you are a VIP on Trakt.tv you can force a series to update it's info at any time.

Miscellaneous
-------------
For more information of Trakt.tv's use of TMDB see these articles [here](https://support.trakt.tv/support/solutions/articles/70000264977-how-do-i-add-a-missing-tv-show-) and [here](https://support.trakt.tv/support/solutions/articles/70000260936-how-does-movie-tv-show-information-metadata-get-updated-how-can-i-refresh-or-sync-trakt-to-tmdb-).     
You can check what DuckieTV knows about a show by going to that show's detail page.    
In order for the show to be correctly placed in the calendar (adjusted to your local date/time) the show needs to have to correct **Country** loaded for the **Network** that is broadcasting the original show.    
For example, *The Block* is broadcast by *Nine Network* in *Australia*. So you need to add or edit *The Block* on TMDB so that the **Country** is *Australia*.    
This in turn allows Trakt.TV to set the *timezone* so that DuckieTV can display the episode date/time correctly for your locale.

What about episode SxxExx mismatching?
--------------------------------------
As you may know, for some series, the episode broadcast naming scheme is not the one that the torrent scene use for the most seeded episode torrent names. For example, the broadcast of *American Pickers* episode *S2017E01* has the most popular 
 torrents under the name *American Pickers S16E14*.     
DuckieTV uses an Entity Cross Reference site called [theXem.de](http://thexem.de/xem/shows) to resolve these differences. If you find that an episodes is incorrectly referenced, consider joining #xem on irc.freenode.net and see if you can talk to someone about getting that series' table updated.     
DuckieTV fetches updates daily to keep the cross references up to date.

How do I get DuckieTV to use the torrent scene's naming or dated scheme for a series' episodes?
-----------------------------------------------------------------------------------------------
Read [this wiki page](https://github.com/SchizoDuckie/DuckieTV/wiki/FAQ#how-do-i-get-duckietv-to-use-the-torrent-scenes-naming-or-dated-scheme-for-a-series-episodes).
