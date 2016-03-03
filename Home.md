# SonarQube Sonargraph Plugin
This serves as an overview to the functionality of this plugin and will contain answers to FAQ.
Release notes with details of recently added/fixed issues are provided at the bottom of the page.
Any questions about the plugin should be sent to support(at)hello2morrow.com

## Compatibility
Sonargraph Plugin Versions 3.1 and newer is only executed for
* Java projects
* Projects that have an assigned quality profile containing at least one active Sonargraph rule.

For compatibility with SonarQube, check http://docs.sonarqube.org/display/PLUG/Plugin+Version+Matrix

Compatibility with Sonargraph: All versions newer than Sonargraph 7.1.6 are compatible with plugin versions above 3.0

## Configuration and Setup
Please check http://www.hello2morrow.com/products/sonargraph/sonar for details.

## Release Notes
### Version 3.5
* Ensure compatibility with SonarQube version 5.2 and later.
* Fix NPE when executing the analysis locally without having generated a Sonargraph report.