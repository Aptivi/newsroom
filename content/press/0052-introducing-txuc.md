+++
date = '2026-12-03T22:41:23+03:00'
title = 'Introducing Textify Unicode Chunkset (TXUC)'
+++

Textify used to open a single XML file that was found within a ZIP archive for three variants of the Unicode Character Database: Simple, UniHan, and Full. However, these files are quite large to open, so we used compression and indexes to try to boost the lookup speed. While this provided a slight performance boost in a lookup for all Unicode characters, we've observed two problems:

  * **The initial lookup is still slow**: Textify took more than half a second to populate Unicode character information for all characters.
  * **The memory consumption is high**: Textify took more than 500 MB of the system memory to perform a single lookup for a single Unicode characters.

Those problems became unacceptable for applications that depend on fast Unicode lookups, especially on systems with limited resources, so we've decided to release a new version of Textify that has a solution to the two above problems.

We are so excited to announce Textify Unicode Chunkset (TXUC)!

Starting from Textify version v2.14.3, we have changed the old method of looking up information for a specific Unicode character, which brought two of the above problems, with the new method using a custom format that Textify uses. With TXUC, lookups have now become significantly faater than before, especially when looking up info for the first time, along with reduced memory footprint, all while maintaining small file sizes with the help of compression.

TXUC doesn't provide information about all Unicode characters in a single dictionary, but it stores such information in chunks of characters (32 characters per chunk by default), which reduced the amount of info needed to parse as an XML document, into which the information is then translated to an appropriate .NET object, called `UnicodeCharInfo`. As a result, lookups become faster than before.

This performance boost was needed for low-resource systems or for applications that need to analyze Unicode data quickly, which TXUC already provides over our older Unicode Character Database parser.

## Get Textify v2.14.3

To update your project to use Textify v2.14.3, please consult the [manual](https://aptivi.gitbook.io/aptivi/csharp-libraries/installation-and-upgrade)
