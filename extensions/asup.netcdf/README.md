<div align="center">

<img src="../../assets/icons/asup.netcdf.svg" width="80" alt="">

# Grids

**Scientific gridded data in aSup: NetCDF, Zarr, GRIB2 and VTK, local or remote, never copied whole.**

`asup.netcdf` · Linux and Windows (x86_64) · ≈ 12 MB · an add-on of [aSup](../../README.md)

</div>

## What it adds

- **Grids tab**: dimensions, variables, CF axes and decoded dates; planes on a map (longitude/latitude or Web Mercator) with layers, legends and time playback; series along time at a clicked point.
- **Formats**: NetCDF-3 and NetCDF-4, UGRID meshes, Zarr v2 and v3, GRIB2, and VTK meshes (`.vtu`, `.vtp`, `.vtk`, `.pvd` series).
- **Remote data** over HTTPS, S3, SFTP and WebDAV, read by byte ranges: only what a plane needs is fetched.
- **Folder catalogs**: a folder indexed into a timeline you can search, with planes and sensor series across files.

## For your agents

The `asup_grids` server: your agents list variables, read planes and series, and show them to you.

## Install

The aSup installer adds it with every other add-on. Otherwise, open the **Extensions** view in aSup
and click **Install** on it. It is installed once for the whole PC, and each profile turns it on or
off.

## Good to know

- Pure Rust readers: no libnetcdf, no libhdf5.
