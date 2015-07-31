#!/usr/bin/python
# -*- coding:utf-8 -*-
import os
import MySQLdb
import requests
import string
from pyquery import PyQuery as pq
import xml.etree.ElementTree as ET
from lxml import etree as ET
import  xml.dom.minidom

db = MySQLdb.connect("1.1.1.1","username","password","mysqldb")
cursor = db.cursor()
try:
        input = raw_input("请输入要查询的域名:").strip()
        cursor.execute("SELECT * FROM xxxx_domain AS domain LEFT JOIN xxxx_domain AS ws ON domain.`id` = ws.`domain_id` WHERE domain.domain = %s AND domain.`status` = '2';",input)
        results = cursor.fetchall()
        for row in results:
                ws_domain_id=row[17]
                #print ws_domain_id
except:
        print "Error: unable to fecth data"

db.close()
domain_id=ws_domain_id
print "查询到%s域名ID是:%d"%(input,domain_id)
os.environ['domain_id']=str(domain_id)
print "----------------------------查询说明如下------------------------------------"
print "-----查询开始时间的格式,例如:2015-07-30T00:00:00--------------------"
print "-----查询结束时间的格式,例如:2015-07-30T03:00:00--------------------"
datefrom =  raw_input("请输入要查询的开始时间:").strip()
dateto   =  raw_input("请输入要查询的结束时间:").strip()
os.environ['datefrom']=str(datefrom)
os.environ['dateto']=str(dateto)

#os.system("echo $datefrom")
#os.system("echo $dateto")
#os.system("echo $domain_id")
os.system('/bin/bash /root/ATM/xml/ceshi/time.sh $domain_id $datefrom $dateto >  curl.xml')
os.system('egrep "<|>" curl.xml  > domain.xml ')

def pretty_xmlfile():
    parser = ET.XMLParser(
        remove_blank_text=False, resolve_entities=True, strip_cdata=True)
    xmlfile = ET.parse("domain.xml", parser)
    pretty_xml = ET.tostring(
        xmlfile, encoding = 'UTF-8', xml_declaration = True, pretty_print = True,)
    file = open("yuming.xml", "w")
    file.writelines(pretty_xml)
    file.close()

if __name__ == '__main__':
    pretty_xmlfile()




dom = xml.dom.minidom.parse('yuming.xml')
root = dom.documentElement
cc=dom.getElementsByTagName('flow-summary')
c1=cc[0]
print "查询到这段时间的总流量为:"
print c1.firstChild.data,"M" 