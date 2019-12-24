

#coding=utf-8
<pre>
import json
from flask import request
from flask import Flask
from werkzeug.routing import BaseConverter
import re
import requests
import redis
import sys
reload(sys)
sys.setdefaultencoding("utf-8")

class RegexConverter(BaseConverter):
    def __init__(self, url_map,*items):
        super(RegexConverter,self).__init__(url_map)
        self.regex = items[0]

app = Flask(__name__)
app.url_map.converters['re'] = RegexConverter

def get_redis():
    return redis.Redis(host='10.85.169.107',port=62016)

def handel_route(route, r):
    proj = route[0]
    route_ = "/".join(route[1:]).strip("/").split("?")[0]
    data = r.hget(proj, route_)
    url = r.hget(proj, "host").strip("/")+"/"+"/".join(route[1:]).strip("/")
    return [url, data]

def update_data(data, res):
    def up(k, v, dic):
	li = k.split(".")
	tmp = res
	count = len(li)
	num=0
	for i in li:
	    num+=1
	    if "[" in i:
		index = int("".join(re.findall("\[(\d+)\]", i)))
		if num==count:
		    tmp[index]=v
		    break
		tmp=tmp[index]
	    else:
		if num==count:
		    tmp[i]=v
		    break
		tmp=tmp[i]
	
    if data:
        data = json.loads(data)
	for k,v in data.items():
	    try:
	        up(k, v, res)
	    except Exception, e:
		print e
    return res

def handel_data(routed, method, args):
    if method=="GET":
	res = requests.get(url=routed[0], params=args).json()
    else:
	res = requests.post(url=routed[0], data=args).json()
    return update_data(routed[1], res)

def get_ord(s):
    count=0
    for i in s:
	count+=ord(i)
    return str(count)

@app.route('/set_data', methods=['GET', 'POST'])
def set_data():
    r = get_redis()
    proj = request.args.get("proj")
    url = request.args.get("url")
    url_li = url.split("/")
    host = "//".join(url_li[0:3:2])
    route = "/".join(url_li[3:-1]+[url_li[-1].split("?")[0]])
    #route = "/".join(url_li[3:])
    data = request.args.get("data")
    r.hset(proj, "host", host)
    r.hset(proj, route, data)
    return "proj: %s host: %s route: %s data: %s"%(proj, host, route, data)


@app.route('/<re(".*"):route>', methods=['GET', 'POST'])
def server(route):
    method = request.method 
    #return route
    route = route.split("/")
    r = get_redis()
    routed = handel_route(route, r)
    res = handel_data(routed, method, request.args.to_dict())
    return json.dumps(res)

if __name__ == '__main__':
    app.run(host="0.0.0.0", port=62222)
</pre>
