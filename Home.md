NewsFeed_RestAPI project created in Python is an example of how to utilize request module in Python to connect and fetch data from restful API (json in this case).

Following File is the Main file to execute.
`ReadURL.py`

It has the Rest_API URL, which I generated after signing up to https://newsapi.org , at the end of the URL you need to provide the key generated for your logged in account.

Output:
_python ReadURL.py _
_The response contains 4 properties_


_status : ok_
_source : the-times-of-india_
_sortBy : top_
_The key articles found and ignored._
_{u'description': u'NEW DELHI: One of the biggest auto makers in the world, General Motors began its India journey in 1996 - much before the likes of Renault and Nissan, and around the same time as Hyundai.', u'title': u'General Motors to wrap India sales: Chevrolet cars that will say farewell - Times of India', u'url': u'http://timesofindia.indiatimes.com/auto/cars/general-motors-to-wrap-india-sales-chevrolet-cars-that-will-say-farewell/articleshow/58733598.cms', u'author': None, u'publishedAt': u'2017-05-19T11:12:00Z', u'urlToImage': u'http://timesofindia.indiatimes.com/photo/msid-58737821/58737821.jpg?103571'}_
_7_
_Triple talaq case: Muslim judge on multi-faith bench kept mum all through - Times of India_

_General Motors to wrap India sales: Chevrolet cars that will say farewell - Times of India_

_Bill to seize property of fugitives unveiled - Times of India_

_Rajinikanth hints he may enter politics soon - Times of India_

_Pak could ignore ICJ order on Jadhav; India may again seek consular access - Times of India_

_ED files PMLA case against Karti Chidambaram - Times of India_


