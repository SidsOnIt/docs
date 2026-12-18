```nix
{ pkgs, ... }: {
  hardware.graphics = { enable = true; enable32Bit = true; };
  hardware.nvidia = { modesetting.enable = true; open = true; };
  services.xserver.videoDrivers = [ "nvidia" ];
  
  services.supergfxd.enable = true;
  services.asusd.enable = true;

  # Audio Stack (with G14 Soft-Mixer Fix)
  security.rtkit.enable = true;
  services.pulseaudio.enable = false;

  services.pipewire = {
    enable = true;
    alsa = { enable = true; support32Bit = true; };
    pulse.enable = true;
    
    wireplumber = {
      enable = true;
      extraConfig."10-softvol"."monitor.alsa.rules" = [{
        matches = [ 
          { "device.name" = "~alsa_card.*"; } 
          { "node.name" = "~alsa_output.*"; } 
        ];
        actions.update-props."api.alsa.soft-mixer" = true;
      }];
    };
  };

  # Blast hardware locks off cards 0-3 instantly before WirePlumber starts
  systemd.user.services.wireplumber.preStart = ''
    for i in 0 1 2 3; do
      ${pkgs.alsa-utils}/bin/amixer -c $i sset Master 100% unmute 2>/dev/null || true
      ${pkgs.alsa-utils}/bin/amixer -c $i sset PCM 100% unmute 2>/dev/null || true
      ${pkgs.alsa-utils}/bin/amixer -c $i sset Speaker 100% unmute 2>/dev/null || true
    done
  '';
}


```