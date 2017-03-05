If you use the Syckle project work-flow management tool, DNote provides a plugin you can use to automate during the <tt>document</tt> phase. Here's the Syckfile entry template with default values (i.e. you don't need to supply a field if the default already matches your needs).

    ---
    dnote:
      service: dnote
      files: **/*.rb
      labels: [ TODO, FIXME, OPTIMIZE, DEPRECATE ]
      formats: index
      output: log/dnote/
      title: Developer's Notes

<code>index</code> if a special format that is the same as <code>html</code>, but saves the file as <code>index.html</code>, instead of <code>notes.html</code>.
