# Setup

## MySQL to PostgresSQL data migration

```sh
# install [pgloader](http://pgloader.readthedocs.io/en/latest/)
brew install pgloader

# create the pg db
rake db:create

# migrate the local mysql db to local 
pgloader  mysql://root@localhost/portfolio_development postgresql:///portfolio18_development
```
```sql
-- undo the schema namespacing
psql> alter schema public rename to original_public;
psql> alter schema portfolio_development rename to public;
```

# ActiveStorage

- run `rake -T images` to see alternatives to below
- run `foreman run rake -T images:whatever` to use the correct ActiveStorage configuration

## Mirror existing attachments

Once mirroring is set up…

```ruby
Slide.all.each{ |s| if s.drop.attached?; b = s.drop.blob; s.drop.attach(io: StringIO.new(b.download), filename: b.filename.to_s, content_type: "image/jpg"); end }
```

## Migrate from old portfolio

```ruby
IMAGE_DIR = "/Users/roop/rails/portfolio/app/assets/images/slide/image"

# singly
s = Slide.find(375)
p = File.join(IMAGE_DIR, s.id.to_s, s.legacy_image)
File.exist? p
s.image.attach(io: File.open(p), filename: File.basename(p), content_type: "image/jpg")

# batch
Slide.order(id: :desc).limit(5).each{|s| p = File.join(IMAGE_DIR, s.id.to_s, "large", s.legacy_image); s.image.attach(io: File.open(p), filename: File.basename(p), content_type: "image/jpg") if File.exist?(p) }
```

## Using AWS CLI

```sh
foreman run aws s3 ls # foreman to use AWS creds from .env

# list files
foreman run aws s3 ls s3://anandarooproy-portfolio18-staging

# delete a file
foreman run aws s3 rm s3://anandarooproy-portfolio18-staging/zCwZ2hX11eXe1QD1DzWaUNka

# delete ALL files (leaving just the empty bucket in place)
foreman run aws s3 rm --recursive s3://anandarooproy-portfolio18-staging
```
