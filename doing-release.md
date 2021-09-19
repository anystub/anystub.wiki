
setup pgp https://central.sonatype.org/publish/requirements/gpg/#installing-gnupg


mvn --batch-mode release:prepare release:perform -Darguments='-Dgpg.skip=false'


settings.xml should contain

    <server>
      <id>ossrh</id>
      <username>****</username>
      <password>*****</password>
    </server>


    <profile>
      <id>ossrh</id>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
        <gpg.executable>gpg2</gpg.executable>
        <gpg.passphrase></gpg.passphrase>
      </properties>
    </profile>



manual close/release in https://oss.sonatype.org/