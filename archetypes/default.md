+++
date = '{{ .Date }}'
draft = true
title = '{{ replace .File.ContentBaseName "-" " " | title }}'
# The post's address: words.vjbe.net/<slug>/ — 5 random lowercase letters and digits
slug = '{{ delimit (first 5 (shuffle (split "abcdefghijklmnopqrstuvwxyz0123456789" ""))) "" }}'
+++
