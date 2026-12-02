Changelog
=========

This document tracks all notable changes to Φ-Down.

.. note::

   The changelog entries below have not yet been backfilled for every patch
   release after ``0.1.22``.

The format is based on `Keep a Changelog <https://keepachangelog.com/en/1.0.0/>`_,
and this project adheres to `Semantic Versioning <https://semver.org/spec/v2.0.0.html>`_.

[Unreleased]
------------

[0.1.34] - 2026-12-02
---------------------

### Added

- Expanded the ``phidown`` agent skill (``skills/phidown`` and ``plugins/phidown/skills/phidown``) with modular workflow references for generic multi-product coupling (``references/coupling.md``), generic EO product + AIS maritime integration (``references/ais.md``), interactive AOI selection & Folium footprint visualization (``references/visualization.md``), and PhiSat-2 CLI/Python patterns (``references/commands.md``).

### Changed

- ``phidown skill add --engine cursor`` now bundles all ``references/*.md`` files into ``.cursor/rules/phidown.mdc`` instead of only ``references/commands.md``.
- Synced ``plugins/phidown/skills/phidown`` with ``skills/phidown``.

[0.1.33] - 2026-11-12
---------------------

### Fixed

- ``CopernicusDataSearcher.query_by_filter(collection_name="SENTINEL-1", product_type="RAW")`` no longer raises ``Invalid product type``. ``RAW`` was missing from the Sentinel-1 product types in ``config.json``, although the docs list it and the search already sends Sentinel-1 RAW queries to OData, because STAC has no Sentinel-1 RAW collection.

[0.1.32] - 2026-11-05
---------------------

### Fixed

- ``polarisationChannels`` matches the exact channel set again on STAC searches. ``VV`` no longer also returns dual-polarisation ``VV&VH`` products, as it did in 0.1.31.
- ``query_by_name`` finds COP-DEM products when given the catalogue name ending in ``.DEM``.
- ``merge-bursts`` and ``merge_burst_safes`` reject an ``output_name`` that contains a path. An absolute path with ``overwrite=True`` deleted the destination and lost the merged output, and ``../`` wrote outside ``output_dir``.
- Downloads no longer skip partial products in ``fast`` mode. A single file must match the catalogue size when known, and a folder without a manifest (DEM, Landsat, SMOS) is downloaded again. Use ``mode="safe"`` to resume such folders file by file.

[0.1.31] - 2026-11-04
---------------------

### Changed
- Product search (``execute_query``, ``query_by_name``, ``search_products_by_name_pattern``) now uses the CDSE STAC API (``https://stac.dataspace.copernicus.eu/v1``) instead of OData. OData collection names, product types, and attribute names are translated to STAC collections and CQL2-JSON filters, and STAC items are mapped back to the existing DataFrame columns.
- Sentinel-1 burst search still uses the OData ``Bursts`` endpoint, because STAC has no burst catalogue.
- Queries that STAC cannot answer fully use OData automatically: ``search_products_by_name_pattern``, Sentinel-1 RAW and searches with no product type, non-COG Sentinel-1 GRD names, collections other than Sentinel-1/2/3/5P/6 and COP-DEM, attributes outside ``stac.STAC_ATTRIBUTES``, filters or page sizes that a collection rejects, and STAC outages.
- Sentinel-1 ``GRD`` filter searches on STAC return the ``_COG`` products. ``query_by_name`` still finds non-COG products.
- OData page failures now raise an error during ``count=True`` pagination instead of returning partial results with a printed warning.
- Burst parameters without ``burst_mode=True``, compact dates such as ``20240617``, non-integer ``top``, and burst ``order_by`` values other than ``ContentDate/Start`` and ``ContentDate/End`` now raise ``ValueError`` when the query is set.
- The burst availability warning now goes to stderr, and the "No AOI" coverage message is a debug log, so CLI JSON output stays valid.
- AOI WKT strings are now rejected when they are ``EMPTY``, have out-of-range longitudes or latitudes, lines without two distinct points, degenerate or self-intersecting polygon rings, or holes outside the outer ring. ``CopernicusDataSearcher``, ``PhiSat2Searcher.query_catalogue``, and AIS AOI filtering all apply these checks.

### Added
- ``phidown.stac`` module with the STAC request builder, pagination, and item mapping.
- Local Sentinel-1 burst assembly: ``merge_burst_safes``, ``discover_burst_safes``, and the ``phidown merge-bursts`` CLI build one SAFE from downloaded burst SAFEs or ZIP archives (``pip install 'phidown[sentinel1]'``), without the online ASF ``burst2safe`` service.
- ``phidown.validate_wkt`` to check a WKT geometry and return it normalized (`#32 <https://github.com/ESA-PhiLab/phidown/issues/32>`_).

### Fixed
- Default ``top=1000`` searches of ``sentinel-2-l2a`` no longer fail with HTTP 400.
- Sentinel-1 RAW product types no longer raise ``KeyError`` when selecting STAC collections.
- ``SLC`` and ``OCN`` searches include the wave mode collections.
- Product dates select by sensing start like OData, and searches with only ``end_date`` work.
- One row per product when STAC holds it under two id forms (Sentinel-6). ``Footprint`` is in the OData ``geography'SRID=4326;...'`` format again.
- STAC requests retry timeouts, and listing collections takes one request instead of 40+ at start-up.
- OData string filters escape quotes and encode date offsets. Burst pagination retries HTTP 429 and sends at most four requests at a time.
- ``--burst-coverage --format json`` prints valid JSON, also when no burst matches.
- ``LANDSAT-8-ESA`` searches use the OData collection name ``LANDSAT-8``.
- ``COP-DEM-GLO-30`` and ``COP-DEM-GLO-90`` product types select their collections, and COP-DEM name patterns search STAC, because OData has no COP-DEM collection.
- ``query_by_name`` finds Sentinel-6, Sentinel-5P, Sentinel-3 and DEM products given without an extension.
- AOI whitespace just inside parentheses no longer causes HTTP 400. Integer attributes given as strings, and Sentinel-3 product groups, now work on OData.
- ``--list --format json`` prints ``[]`` when nothing matches.
- Single-file products (Sentinel-5P ``.nc``) download in fast and safe mode. They failed before because the path was treated as a folder.
- Download checks accept every product layout, not only ``manifest.safe``, so Sentinel-3, Sentinel-6, Sentinel-5P, DEM and SMOS products are no longer reported as failed or incomplete.
- ``s5cmd`` is found next to the Python interpreter when its environment is not activated, as in notebook kernels.
- Products without an S3 path report a clear message instead of raising ``KeyError``.
- Burst searches by ``parent_product_name`` use the dates in the name when no dates are given. These queries took 18-36 s and could exceed the request timeout; they now take under a second.
- ``merge-bursts`` output was checked against a real parent SLC, which fixed: tie points missing from the measurement TIFF; repeated geolocation grid points and points beyond the image; noise azimuth vectors shifted once per burst; datatake IDs in decimal instead of hex in names; the source ``imageNumber``; manifest slice flags and ANX times describing the parent; manifest schema references with no target; RFI reports and the slice list of absent bursts; generated XML namespace prefixes; manifest footprints that were longitude first and covered the whole parent slice; polarisations not in the product; image statistics, which now cover all pixels with I and Q separate; and manifest metadata links, which now point to each dataset's own annotations.
- ``merge-bursts`` rejects bursts from different datatakes.
- ``merge-bursts`` accepts a folder of burst ZIP archives, which is what ``download_bursts`` writes.
- Coverage is measured for point and line AOIs, and the AOI centroid is correct across the antimeridian.
- ``plot_kml_coordinates`` reads KML files with a default namespace, and ``get_ais_data`` checks the AOI before downloading data.

[0.1.30] - 2026-09-01
---------------------

### Changed
- Updated Sentinel-1 burst availability guidance to reflect the CDSE catalogue rather than an obsolete fixed start date.
- Preserved user-requested burst date filters while adding catalogue-dependent availability guidance.

[0.1.27] - 2026-04-20
---------------------

### Added
- PhiSat-2 INSULA provider support through the new ``PhiSat2Searcher`` Python API
- CLI provider selection with ``--provider phisat2`` for PhiSat-2 search and download flows
- Shared ``.s5cfg`` support for both CDSE ``[default]`` credentials and PhiSat-2 ``[phisat2]`` credentials

### Changed
- ``--reset`` now rewrites only the active provider section inside ``.s5cfg`` instead of overwriting the whole file
- README and Sphinx guides now document exactly how to insert the ``[phisat2]`` block below the existing ``[default]`` block
- Added a dedicated PhiSat-2 reference guide and API reference coverage for ``phidown.phisat2``
- Release notes now include the 0.1.27 code-change summary, file inventory, dependency update, and targeted verification command
- Package metadata and docs now report version ``0.1.27``

### Fixed
- Local pytest runs now prioritize the checked-out repository over unrelated editable installs elsewhere on the machine

[0.1.26] - 2026-03-15
---------------------

### Added
- ``query_by_filter(skip=...)`` for manual page offsets when fetching a single result page at a time
- ``mode="fast"`` and ``mode="safe"`` for product downloads in the Python API and CLI
- Native resumable product download support with persisted state tracking and dedicated tests
- Enhanced retry behavior in safe mode with automatic exponential backoff and clear progress messages:

  * 🔄 Attempt indicators showing current/total attempts
  * ⚠️ Retry warnings with countdown timers before next attempt
  * ✅ Success confirmation messages
  * ❌ Failure summaries after exhausting all retries
  
- Support for additional AOI WKT geometry types across search helpers and footprint visualization
    
  .. code-block:: python
  
     from phidown.search import CopernicusDataSearcher
  
     filters = dict(
         collection_name="SENTINEL-1",
         product_type="GRD",
         start_date="2024-01-01T00:00:00",
         end_date="2024-01-31T23:59:59",
         top=20,
     )
  
     searcher = CopernicusDataSearcher()
     searcher.query_by_filter(**filters, skip=0)
     page_1 = searcher.execute_query()
  
     searcher.query_by_filter(**filters, skip=20)
     page_2 = searcher.execute_query()
  
     # Use `skip` when a frontend needs one page at a time.
     # `count=True` still performs eager multi-page retrieval and cannot be combined with `skip`.

### Changed
 - Documented manual pagination examples in Sphinx guides
- Clarified that ``count=True`` still performs eager multi-page retrieval and cannot be combined with ``skip``
- ``fast`` mode now prefers the ``s5cmd`` transfer path, while ``safe`` mode uses native resumable downloads
- CLI and user guides now document ``--mode`` as the primary download selector and treat ``--robust`` / ``--resume-mode`` as compatibility paths
- Download state files are now stored in ``.phidown/download_state.json`` subdirectory to keep metadata separate from downloaded products

### Fixed
- Resolved a download mode precedence bug where ``resume_mode='off'`` could override
  an explicitly provided ``mode='safe'``, causing downloads to run in non-resumable
  ``fast`` mode unexpectedly.
- Product footprint plotting now accepts non-polygon AOIs that are valid in the search API
- Download retries no longer re-prompt credentials on every attempt when ``--reset`` is used

[0.1.22] - 2025-10-18
---------------------

### Added
- **Burst Mode Download API**: Complete integration for searching and downloading Sentinel-1 SLC bursts
  - New ``get_token()`` function for obtaining CDSE authentication tokens
  - New ``download_burst_on_demand()`` function for on-demand burst processing and download
- **Documentation**: Comprehensive burst mode documentation
  - New ``burst_mode.rst`` documentation page with detailed examples
  - Seven practical burst search examples covering different use cases
  - Complete workflow examples combining search and download
  - Common use cases: InSAR time series, regional analysis, product decomposition, systematic monitoring
- **Example Notebooks**: Added ``6_burst_search_examples.ipynb`` demonstrating burst functionality

### Changed
- Updated logging throughout ``downloader.py`` to use logger instead of print statements
- Improved error messages with clearer context and emoji indicators
- Enhanced docstrings with Google-style formatting for all burst-related functions

### Fixed
- UUID validation for burst IDs with proper error handling
- Better handling of redirect responses during burst processing

[0.1.21] - 2025-10-17
---------------------

### Added
- **Progress bar**: Full progress bar support for downloads using ``tqdm``

### Changed
- ``search.py``: Refactored search logic to improve performance
- ``downloader.py``: Refactored download logic to integrate progress bar seamlessly



[0.1.20] - 2025-10-07
---------------------

### Added
- **Sentinel-1 SLC Burst Mode Support**: Full integration for searching individual Sentinel-1 SLC bursts
  
  - Access individual bursts from SLC products without downloading full scenes
  - Burst availability depends on the CDSE catalogue and may vary by acquisition date, area, platform, and acquisition mode. Please verify availability for the requested query.
  - 12 new burst-specific search parameters:
    
    - ``burst_id``: Unique identifier for a specific burst
    - ``absolute_burst_id``: Global unique burst identifier
    - ``swath_identifier``: Swath name (IW1, IW2, IW3, EW1-EW5)
    - ``parent_product_name``: Name of the parent SLC product
    - ``parent_product_type``: Type of parent product (IW_SLC__1S, EW_SLC__1S)
    - ``parent_product_id``: Parent product identifier
    - ``datatake_id``: Datatake identifier
    - ``relative_orbit_number``: Relative orbit number for burst filtering
    - ``operational_mode``: Acquisition mode (IW, EW)
    - ``polarisation_channels``: Polarization channels (VV, VH, HH, HV)
    - ``platform_serial_identifier``: Sentinel-1 satellite (A, B)
    
- **Burst Mode Documentation**: Comprehensive guide for Sentinel-1 SLC burst searching
- **Burst Search Examples Notebook**: Interactive Jupyter notebook with 9 detailed examples:
  
  - Basic burst search with temporal filters
  - Spatial filtering with area of interest (AOI)
  - Search by specific Burst ID
  - Filter by swath identifier and polarization
  - Search bursts from parent products
  - Orbit direction and relative orbit filtering
  - Advanced multi-parameter searches
  - Burst result analysis and statistics
  - Visualization of burst footprints
  
- **Enhanced Configuration**: Updated ``config.json`` with burst-specific validation:
  
  - Valid parent product types
  - Valid swath identifiers
  - Valid operational modes
  - Burst-specific field definitions

### Changed
- **Query Builder**: Updated ``_build_query()`` to use Bursts endpoint when ``burst_mode=True``
- **Filter Logic**: Enhanced filter building to handle burst-specific parameters
- **Display Results**: Improved ``display_results()`` method to show appropriate columns for burst vs product mode
- **Date Filters**: Modified date filtering operators for burst mode compatibility (uses ``ge/le`` instead of ``gt/lt``)
- **Orbit Direction**: Updated orbit direction filtering to use different operators in burst mode
- **Validation**: Added comprehensive parameter validation for burst-specific fields

### Fixed
- Date format validation to support standard ISO 8601 format
- Column selection in ``display_results()`` to handle missing columns gracefully
- Burst mode integration with existing search functionality
- Backward compatibility with non-burst searches

### Technical Details
- Burst searches use the ``/odata/v1/Bursts`` endpoint
- Excludes ``$expand=Attributes`` parameter in burst mode
- Returns burst-specific metadata including footprint, swath, and parent product information
- Fully compatible with existing spatial (WKT polygon), temporal, and orbit filters

[0.1.19] - 2024-09-20
---------------------

### Added
- notebook with examples for Sentinel-1 GRD, SLC, RAW products matching
- pilot for AIS data search and download integration


[0.1.18] - 2024-08-19
---------------------

### Changed
- search.py updated to be more robust against wrong WKT AOI inputs (#15)


[0.1.17] - 2024-08-01
---------------------

### Added
- Landsat-8 reference guide with detailed product types

### Changed
- config.json updated to include Landsat-8 collection
- Improved Landsat-8 search examples with realistic use cases
- Enhanced Landsat-8 product type documentation (how_to_start.ipynb)


[0.1.16] - 2024-07-15
---------------------

### Added
- Updated Sentinel-2 reference guide with correct parameters from OpenSearch descriptor
- Comprehensive Sentinel-2 MSI documentation with all product types
- Detailed examples for Level-1C and Level-2A products
- Cloud cover filtering examples and best practices
- Tile-based search documentation with MGRS tile identifiers
- Processing baseline filtering capabilities
- Mission take ID search functionality
- Enhanced Sentinel-3 ocean and land products support
- Sentinel-3 OLCI (Ocean and Land Colour Instrument) documentation
- Sentinel-3 SLSTR (Sea and Land Surface Temperature Radiometer) documentation
- Sentinel-3 SRAL (SAR Radar Altimeter) documentation
- Sentinel-3 MWR (MicroWave Radiometer) documentation
- Comprehensive Sentinel-3 product type reference
- Sentinel-3 instrument-specific search parameters
- Sentinel-3 timeliness and processing level filtering

### Changed
- Corrected Sentinel-2 documentation (was incorrectly showing Sentinel-1 content)
- Enhanced parameter documentation with proper OpenSearch attributes
- Improved search examples with realistic use cases
- Better organization of product types and processing levels
- Updated technical specifications for Sentinel-2 MSI
- Improved Sentinel-3 search parameter organization
- Enhanced multi-mission search capabilities
- Better documentation structure for ocean and land products

### Fixed
- Sentinel-2 reference guide content alignment with actual API parameters
- Parameter mapping between direct parameters and attributes dictionary
- Documentation examples for proper attribute usage
- Product type identifiers and their descriptions
- Sentinel-3 instrument parameter validation
- Cross-mission search consistency
- Product type filtering for ocean and land applications

[0.1.13] - 2024-12-XX
---------------------

### Added
- Interactive polygon selection tools
- Jupyter notebook support with ipyleaflet integration
- Visualization capabilities with folium
- Enhanced search functionality with multiple filters
- S3 download support for faster data access

### Changed
- Improved error handling and logging
- Enhanced credential management
- Better configuration file support
- Optimized search performance

### Fixed
- Authentication issues with Copernicus Data Space
- Download reliability improvements
- Cross-platform compatibility

[0.1.12] - 2024-11-XX
---------------------

### Added
- Cloud cover filtering for optical missions
- Orbit direction filtering for SAR missions
- Enhanced product type validation
- Batch download capabilities

### Changed
- Improved API response handling
- Better error messages and logging
- Enhanced configuration management

### Fixed
- Search parameter validation
- Memory usage optimization
- Network timeout handling

[0.1.11] - 2024-10-XX
---------------------

### Added
- Support for Sentinel-5P atmospheric data
- Enhanced WKT polygon validation
- Progress tracking for downloads
- Configurable timeout settings

### Changed
- Refactored search module for better maintainability
- Improved test coverage
- Enhanced documentation

### Fixed
- Edge cases in date parsing
- Polygon coordinate validation
- Large file download stability

[0.1.10] - 2024-09-XX
---------------------

### Added
- Support for Sentinel-3 ocean and land products
- Advanced filtering capabilities
- Result caching for improved performance
- Custom attribute filtering

### Changed
- Modernized authentication workflow
- Enhanced pandas DataFrame integration
- Improved error handling

### Fixed
- Unicode handling in product names
- Time zone handling for dates
- Memory leaks in large result sets

[0.1.9] - 2024-08-XX
--------------------

### Added
- Comprehensive test suite
- CI/CD pipeline integration
- Code quality checks with flake8
- Type hints throughout the codebase

### Changed
- Refactored codebase for better structure
- Improved documentation strings
- Enhanced logging system

### Fixed
- Dependency version conflicts
- Cross-platform path handling
- SSL certificate verification issues

[0.1.8] - 2024-07-XX
--------------------

### Added
- Support for multiple Sentinel missions
- Flexible search parameter configuration
- Result visualization tools
- Export functionality for search results

### Changed
- Improved API client architecture
- Enhanced configuration management
- Better error reporting

### Fixed
- Authentication token refresh
- Large query result handling
- Network connectivity issues

[0.1.7] - 2024-06-XX
--------------------

### Added
- Initial Sentinel-2 support
- Basic search functionality
- Download capabilities
- Configuration file support

### Changed
- Core architecture improvements
- Enhanced logging system
- Better error handling

### Fixed
- Initial stability issues
- Authentication problems
- Download interruption handling

[0.1.6] - 2024-05-XX
--------------------

### Added
- Sentinel-1 SAR data support
- Product type filtering
- Date range filtering
- Area of interest support

### Changed
- Improved search API design
- Enhanced credential management
- Better documentation

### Fixed
- Search query construction
- Result parsing issues
- Download path handling

[0.1.5] - 2024-04-XX
--------------------

### Added
- Basic Copernicus Data Space integration
- Authentication system
- Simple search interface
- Download functionality

### Changed
- Initial API design
- Core module structure
- Basic configuration system

### Fixed
- Initial implementation bugs
- Authentication workflow
- Basic functionality issues

[0.1.4] - 2024-03-XX
--------------------

### Added
- Project initialization
- Basic package structure
- Core dependencies
- Initial documentation

### Changed
- Project setup and configuration
- Development environment setup
- Basic module architecture

### Fixed
- Package installation issues
- Import problems
- Basic functionality setup

[0.1.3] - 2024-02-XX
--------------------

### Added
- Initial project structure
- Basic utility functions
- Configuration management
- Error handling framework

### Changed
- Core architecture design
- Module organization
- Development workflow

### Fixed
- Package structure issues
- Import path problems
- Basic setup issues

[0.1.2] - 2024-01-XX
--------------------

### Added
- Early prototype functionality
- Basic API design
- Initial testing framework
- Documentation structure

### Changed
- Project architecture
- API design patterns
- Development approach

### Fixed
- Prototype issues
- Basic functionality
- Setup problems

[0.1.1] - 2023-12-XX
--------------------

### Added
- Initial proof of concept
- Basic functionality outline
- Development environment setup
- Project planning

### Changed
- Project scope definition
- Technical approach
- Development strategy

### Fixed
- Initial setup issues
- Basic proof of concept
- Early development problems

[0.1.0] - 2023-11-XX
--------------------

### Added
- Initial project creation
- Basic package structure
- Core concept development
- Project documentation

This is the initial release of Φ-Down, providing basic functionality for searching and downloading Copernicus satellite data.

### Features
- Search Copernicus Data Space catalog
- Download satellite products
- Basic authentication system
- Configuration management
- Error handling and logging

### Supported Missions
- Sentinel-1 (SAR)
- Sentinel-2 (Optical)
- Basic support for other Copernicus missions

### Known Issues
- Limited error handling in some edge cases
- Performance optimization needed for large datasets
- Documentation improvements required

Migration Guide
===============

From 0.1.12 to 0.1.13
---------------------

### New Features
- Interactive tools now available with ``pip install phidown[viz]``
- Enhanced visualization capabilities

### Breaking Changes
- None

### Deprecated
- None

From 0.1.11 to 0.1.12
---------------------

### New Features
- Cloud cover filtering now available for all optical missions
- Orbit direction filtering for SAR missions

### Breaking Changes
- None

### Deprecated
- Old configuration format (still supported but deprecated)

From 0.1.10 to 0.1.11
---------------------

### New Features
- Sentinel-5P support added
- Enhanced polygon validation

### Breaking Changes
- None

### Deprecated
- None

Support Policy
==============

### Supported Versions
- **0.1.13**: Current stable version (full support)
- **0.1.12**: Previous stable version (security updates only)
- **0.1.11**: End of life

### Python Support
- **Python 3.10+**: Fully supported
- **Python 3.9**: End of life
- **Python 3.8**: End of life
- **Python 3.7**: End of life

### Platform Support
- **macOS**: Fully supported
- **Linux**: Fully supported  
- **Windows**: Fully supported

For older versions or specific support needs, please contact the maintainers or check the GitHub repository.
