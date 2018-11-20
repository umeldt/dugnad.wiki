<dl>
  <dt>`title`</dt>
  <dd>project title, keep it short and sweet</dd>

  <dt>`hidden`</dt>
  <dd>set this to `true` to hide the project from the overview page</dd>

  <dt>`type`</dt>
  <dd>project type, only `document` is supported in the current version</dd>

  <dt>`image` (url)</dt>
  <dd>preview image for the project, will show up on the overview page</dd>

  <dt>`description`</dt>
  <dd>a description of the project</dd>

  <dt>`georeference`</dt>
  <dd>set this to `true` if this project requires georeferencing / map support</dd>

  <dt>`source`</dt>
  <dd>a dictionary, defines the source document/database for this project
    <dl>
      <dt>`dzi`</dt>
      <dd>absolute or relative url of the dzi directory</dd>

      <dt>`pages`</dt>
      <dd>the number of pages in the source document</dd>

      <dt>`shift`</dt>
      <dd>if there are filler pages in the source document, use this to set the offset for the first page</dd>

      <dt>`index`</dt>
      <dd>array of pages that should be selectable from the top menu</dd>
    </dl>
  </dd>

  <dt>`markings`</dt>
  <dd>set this to `true` if the user should be able to draw and mark areas of the source document</dd>

  <dt>`forms`</dt>
  <dd>this is where the project's available terms are defined. `forms` is a dictionary of named groupings of terms, each of which is an array defining the terms. each term is again a dictionary, consisting of a term name (`name`) and the input type (`type`), and optionally any help text related to the term (`help`). supported types are as follows:
    <dl>
      <dt>`text`</dt>
      <dd>a text box</dd>

      <dt>`textfield`</dt>
      <dd>suitable for multi-line user input</dd>

      <dt>`hidden`</dt>
      <dd>will not show up in the interface. used for georeferencing or to store the current page the user was looking at when submitting a transcription</dd>

      <dt>`checkbox`</dt>
      <dd>used for boolean data</dd>

      <dt>`annotation`</dt>
      <dd>adds all required inputs for allowing the user to draw and mark the source document</dd>
    </dl>
  </dd>

  <dt>`order`</dt>
  <dd>the order in which the groupings of terms are presented in the ui</dd>
</dl>
