### Fetch Geo Data to accompany the book
    #Crispy
    import urllib2, zipfile
    headers={ 'User-Agent':'right here some Bacon' }
    url='http://ipython.rossant.net/'
    filename='cities.zip'
    folder='geodata'
    fullurl=url+filename
    req=urllib2.Request(fullurl,None,headers)
    rep=urllib2.urlopen(req).read()
    with open(filename, 'wb')as f:
        f.write(rep)
    with zipfile.ZipFile(filename) as zip:
    zip.extractall(folder)