Extras en Reportes
External id
En fixmystreet/perllib/FixMyStreet/SendReport/Open311.pm
if ($row->cobrand eq 'pormibarrio') {
            $row->extra( [ { 'name' => 'external_id', 'value' => $row->id  } ]  );
            $revert = 1;
            print "PORMIBARRIO \n";
        }
En
fixmystreet/perllib/FixMyStreet/Cobrand/PorMiBarrio.pm
sub process_extras {
	my $self = shift;
    my $c = shift;
    my $body = shift;
    my $extra = shift;

	if ( _HASH0( $extra ) ) {
		$extra->{category} = 'Nueva Cat';
		$extra->{document} = '987654';
	}
}

Street address
Open311
fixmystreet/perllib/Open311.pm
En _populate_service_request_params()
if ( $problem->{address_string} ){
        $params->{address_string} = $problem->{address_string};
    }
SendReport
my $lat=$h->{latitude};
            my $long=$h->{longitude};

            use LWP::Simple;
            my $url = 'http://nominatim.openstreetmap.org/reverse?format=xml&lat='.$lat.'&lon='.$long.'&zoom=18&addressdetails=1';
            my $resp = get($url);
            die "Couldn't get resource" unless defined $resp;
            use XML::Simple qw(:strict);
            my $parsed = XMLin( $resp, KeyAttr => 'addressparts', ForceArray => [], ContentKey => '-content' );
            my @number_arr = split(',', $parsed->{addressparts}->{house_number});
            use integer;
            my $key = (($#number_arr+1)/2);
            $key += (($#number_arr+1)%2);
            $key -= 1;
            my $number = $number_arr[$key];
            binmode(STDOUT, ":utf8");
            my $street = $parsed->{addressparts}->{road}.', '.$number.', '.$parsed->{addressparts}->{suburb}.', '.$parsed->{addressparts}->{postcode};
            $row->{address_string} = $street;#closest_address
            $revert = 1;