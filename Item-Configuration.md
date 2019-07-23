`if (foundMaterial.isPresent()) {`
            `Material type = foundMaterial.get();`
            `ItemBuilder itemBuilder = new ItemBuilder(type);`
            `ItemStack itemStack = itemBuilder.build();`

            `if (configuration.isSet(basePath + "amount"))`
                `itemBuilder.amount(configuration.getInt(basePath + "amount"));`

Hello