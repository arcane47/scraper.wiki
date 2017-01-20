## # Revised Installation to Support 7zip Scraping

     $ sudo apt-get install p7zip-full
     $ go get github.com/arcane47/lzmadec
     $ go get github.com/arcane47/scraper
     $ find ./$GOPATH/src/github.com/arcane47/scraper -type f -exec sed -i -e 's/sselph/arcane47/g' {} \;
     $ go build github.com/arcane47/scraper
