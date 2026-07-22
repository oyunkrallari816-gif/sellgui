package com.example.sellgui;

import net.milkbowl.vault.economy.Economy;
import org.bukkit.plugin.RegisteredServiceProvider;
import org.bukkit.plugin.java.JavaPlugin;

public class SellPlugin extends JavaPlugin {

    private static SellPlugin instance;
    private Economy economy;

    @Override
    public void onEnable() {
        instance = this;
        saveDefaultConfig();

        boolean economyReady = setupEconomy();
        if (!economyReady) {
            getLogger().warning("Vault/ekonomi eklentisi bulunamadı. Satış işlemleri para vermeyecek!");
        }

        getCommand("satis").setExecutor(new SellCommand());
        getServer().getPluginManager().registerEvents(new SellGUIListener(), this);

        getLogger().info("SellGUI etkinleştirildi.");
    }

    private boolean setupEconomy() {
        if (getServer().getPluginManager().getPlugin("Vault") == null) {
            return false;
        }
        RegisteredServiceProvider<Economy> rsp = getServer().getServicesManager().getRegistration(Economy.class);
        if (rsp == null) {
            return false;
        }
        economy = rsp.getProvider();
        return economy != null;
    }

    public static SellPlugin getInstance() {
        return instance;
    }

    public Economy getEconomy() {
        return economy;
    }
}
