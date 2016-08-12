# leap_sample_gem
Updated: 8/12/2016

## Description
This gem calls the following Open API   

- Google Maps Geocoding API
 - https://developers.google.com/maps/documentation/geocoding/intro?hl=ja
 - 現在地の住所を入力から、 geocode ( lng, lat ) を取得

- カーリル図書館　API
 - https://calil.jp/doc/api.html
 - geocode から近隣の図書館を検索

## PREREQUISITES
* open-uri gem

## USAGE
This API searches libraries from your address.  
* search_library(address:, calilapp_key:)   
 * parameter: address, a API key for http://calil.jp   
 * return: library lists if found