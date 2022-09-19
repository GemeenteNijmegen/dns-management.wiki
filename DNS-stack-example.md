This page contains an example of a dns-stack class that can be used to create an project specific subdomain in the account root hosted zone (e.g. a subdomain in auth-prod.csp-nijmegen.nl)

<details>


```ts
import * as route53 from '@aws-cdk/aws-route53';
import * as SSM from '@aws-cdk/aws-ssm';
import * as core from '@aws-cdk/core';

export class DnsStack extends core.Stack {

    // Below references the new hosted zone separeted from webformulieren
    static readonly accountRootHostedZoneId: string = '/gemeente-nijmegen/account/hostedzone/id';
    static readonly accountRootHostedZoneName: string = '/gemeente-nijmegen/account/hostedzone/name';

    private hostedZone: route53.HostedZone;
    private accountRootZone: route53.IHostedZone;

    constructor(scope: core.Construct, id: string, props: core.StackProps) {
        super(scope, id, props);

        // Import account hosted zone
        const accountRootZoneId = SSM.StringParameter.valueForStringParameter(this, DnsStack.accountRootHostedZoneId);
        const accountRootZoneName = SSM.StringParameter.valueForStringParameter(this, DnsStack.accountRootHostedZoneName);
        this.accountRootZone = route53.HostedZone.fromHostedZoneAttributes(this, 'account-root-zone', {
            hostedZoneId: accountRootZoneId,
            zoneName: accountRootZoneName,
        });

        // Create project subomain hosted zone
        const zoneName = `subdomain.${this.accountRootZone.zoneName}`;
        this.hostedZone = new route53.PublicHostedZone(this, 'project-zone', {
            zoneName,
        });

        // Register the new zone in the account root zone
        if (!this.hostedZone.hostedZoneNameServers) {
            throw 'No name servers found for our hosted zone, cannot create dns stack';
        }
        new route53.ZoneDelegationRecord(this, 'project-zone-delegation', {
            nameServers: this.hostedZone.hostedZoneNameServers,
            zone: this.accountRootZone,
            recordName: zoneName,
        });

    }

    /**
     * Set the DS record in the account root zone.
     * TODO do this using a custom resource (this is not deployable in one go
     * as dnssec schould be enabled first, then the record can be created...)
     * @param props
     */
    addDsRecords(environmentIsAccp: boolean) {
        var record = '';
        if (environmentIsAccp) {
            record = '52561 13 2 F062826A0E589764457C1EE15F82BC3E8A5B95D11968267996AE2BCAB67969B0';
        } else {
            // Prod record
            record = '60066 13 2 05FF69C70030440C3C3A0CF93371517078487EFC13155BAEA2A9E940DF6BB646';
        }

        if (record) {
            new route53.DsRecord(this, 'ds-record', {
                zone: this.accountRootZone,
                recordName: this.hostedZone.zoneName,
                values: [record],
                ttl: core.Duration.seconds(3600),
            });
        }
    }

}
```
</details>