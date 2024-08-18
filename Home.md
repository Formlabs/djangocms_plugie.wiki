"Plugie" comes from **Plugin Importer/Exporter - PlugIE**. It is an app that extends [Django CMS](https://docs.django-cms.org/en/latest/) capabilities. While Django CMS allows you to copy, cut, and paste plugins within a page and even between different pages in the same CMS, Plugie allows you to serialize your plugins into a JSON file to later import into a page that might live in another CMS. 

This is the developer documentation. To get an overview of using Plugie, please take a look at the [README](https://github.com/Formlabs/djangocms_plugie) file.

## [Quick Demo](https://github.com/Formlabs/djangocms_plugie/wiki/Quick-Demo)
![export](https://github.com/user-attachments/assets/ae9a3dd3-42b8-43cb-9111-ecddaba0d525)


## [Tutorials](https://github.com/Formlabs/djangocms_plugie/wiki/Tutorials)

**Start here if you are new to Plugie**:

- installation
- configuring 
- adding custom serializer/deserializer methods

## [Plugie CLI](https://github.com/Formlabs/djangocms_plugie/wiki/Plugie-CLI)

Plugie comes with a simple CLI tool for setting up your project and make it work 'out-of-the-box' with Django CMS.

## [References](https://github.com/Formlabs/djangocms_plugie/wiki/References)

Technical reference material, for

- CLI commands
- flowchart
- custom and built-in methods
- configuration
- etc.

## [Compatibility Table](https://github.com/Formlabs/djangocms_plugie/wiki/Django-Django-CMS-Compatibility-table)

✓ indicates that the version has been tested and works. × indicates that it has not been tested, or is known to be incompatible

<table>
  <thead>
    <tr>
      <th rowspan="2">Plugie</th>
      <th colspan="3">Django CMS</th>
    </tr>
    <tr>
      <th><=3.6</th>
      <th>3.7</th>
      <th>4.1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0.1.x</td>
      <td> ✓ </td>
      <td>×</td>
      <td>×</td>
    </tr>
    <tr>
      <td>1.0.x</td>
      <td>×</td>
      <td> ✓ </td>
      <td> ✓ </td>
    </tr>
  </tbody>
</table>