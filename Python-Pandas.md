[Blog](http://mchirico.com/)

Reading in data from a url

```python
import pandas as pd

# Read in the data
def readTZ():
    url="https://storage.googleapis.com/montco-stats/tz.csv"
    d=requests.get(url).content
    d=pd.read_csv(io.StringIO(d.decode('utf-8')),
                  header=0,names=['lat', 'lng','desc','zip','title','timeStamp','twp','e'],
            dtype={'lat':str,'lng':str,'desc':str,'zip':str,
                  'title':str,'timeStamp':datetime.datetime,'twp':str,'e':int})
    d=pd.DataFrame(d)
    return d

d=readTZ()
d.index = pd.DatetimeIndex(d.timeStamp)


```

Grouping the data

```python


     d.index = pd.DatetimeIndex(d.timeStamp)
     g = d.groupby([pd.TimeGrouper('1D'), 'title'])
     g['title'].count()
     gg=g['title'].count().unstack().fillna(0)

     r=gg.reset_index()
     r=r.rename(columns = {'index':'date'})

```

  Flatten  z


```python
     [item for sublist in z for item in sublist]


```


