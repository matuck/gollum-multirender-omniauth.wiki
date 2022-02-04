== Admonitions

=== HTML Rendering
By default admonitions render differently than how asciidoctor would render them.  To correct this items needs to be changed in the config.rb file.  This snippet here fixes the html rendering
[source,ruby]
.config.rb
----
GitHub::Markup.markups.reject! {|_name, markup| markup.regexp.to_s == '(?-mix:adoc|asc(iidoc)?)' }

GitHub::Markup.markup(:asciidoc, :asciidoctor, /adoc|asc(iidoc)?/, ["AsciiDoc"]) do |filename, content, options: {}|
  attributes = {
    'showtitle' => '@',
    'idprefix' => '',
    'idseparator' => '-',
    'sectanchors' => nil,
    'env' => 'github',
    'env-github' => '',
    'source-highlighter' => 'html-pipeline'
  }
  if filename
    attributes['docname']       = File.basename(filename, (extname = File.extname(filename)))
    attributes['docfilesuffix'] = attributes['outfilesuffix'] = extname
  else
    attributes['outfilesuffix'] = '.adoc'
  end
  Asciidoctor::Compliance.unique_id_start_index = 1
  Asciidoctor.convert(content, :safe => :safe, :attributes => attributes)
end
----

=== Icons
If you want the icons and other things to load you will need to add custom css and update wiki options.

==== Custom CSS
First custom css has to be turned on in config.rb

[source,ruby]
.config.rb
----
wiki_options = {
  :css => true
}

Precious::App.set(:wiki_options, wiki_options)
----

Now a file named custom.css needs to be created in the root of the repository.  The contents of custom.css needs to include the css for https://fontawesome.com/v4.7/get-started/[Font Awesome 4.7.0].  In this file you will need to modify the path to the fonts to the path used in the next section.  The custom.css file also needs to include the https://github.com/asciidoctor/asciidoctor/blob/main/src/stylesheets/asciidoctor.css[Asciidoctor default stylesheet].

==== Fonts
The fonts from https://fontawesome.com/v4.7/get-started/[Font Awesome 4.7.0] have to be uploaded as well.  I would recommend putting them in a /fonts directory.